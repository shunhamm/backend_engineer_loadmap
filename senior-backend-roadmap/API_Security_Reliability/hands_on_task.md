# API Security & Reliability - 実践課題

## この実践課題の使い方

### Fail-First Approach（失敗から学ぶ）

シニアエンジニアは、**バグを経験してから修正する**ことで理解を深めます。

1. **Step 1**: バグのあるコードを実装
2. **Step 2**: バグを再現（2重課金、DoS攻撃、トークン漏洩）
3. **Step 3**: 修正（SETNX、Sliding Window、Rotation）
4. **Step 4**: 修正が正しいことを検証

### モバイルでの実装を想定

- コードは折りたたみで表示
- 長いコードブロックは避け、差分を強調
- AI Code Reviewプロンプトを活用

---

## Section 0: Code Review on Mobile（モバイルでコードレビュー）

### なぜコードレビューが重要か

シニアエンジニアは、**コードを読むだけで問題を見抜く**能力が求められます。

以下のコードを、モバイルで読んで、問題を指摘してください。

---

### Code Review Quiz 1: Idempotency

<details>
<summary><strong>📱 コードを表示（タップ）</strong></summary>

```python
@app.post("/api/payment")
def create_payment(idempotency_key: str, amount: int):
    existing = redis.get(f"idempotency:{idempotency_key}")
    if existing:
        return {"status": "already_processed"}

    transaction_id = process_payment(amount)
    redis.set(f"idempotency:{idempotency_key}", transaction_id)
    return {"transaction_id": transaction_id}
```

</details>

**質問**:
1. このコードの問題は何ですか？
2. どのような状況で2重課金が発生しますか？
3. どう修正すればよいですか？

---

### Code Review Quiz 2: Rate Limiting

<details>
<summary><strong>📱 コードを表示（タップ）</strong></summary>

```python
@app.before_request
def rate_limit():
    user_id = request.headers.get("User-ID")
    key = f"rate_limit:{user_id}:{int(time.time() / 60)}"

    count = redis.incr(key)
    redis.expire(key, 60)

    if count > 100:
        abort(429, "Too Many Requests")
```

</details>

**質問**:
1. このコードの問題は何ですか？
2. 攻撃者はどうやってレート制限を突破しますか？
3. どう修正すればよいですか？

---

### Code Review Quiz 3: JWT Logout

<details>
<summary><strong>📱 コードを表示（タップ）</strong></summary>

```python
@app.post("/api/login")
def login(username: str, password: str):
    user = authenticate(username, password)
    token = jwt.encode({"user_id": user.id, "exp": time.time() + 7*86400}, SECRET_KEY)
    return {"token": token}

@app.post("/api/logout")
def logout():
    return {"message": "Logged out"}
```

</details>

**質問**:
1. このコードの問題は何ですか？
2. ログアウト後も、トークンは有効ですか？
3. どう修正すればよいですか？

---

## Task 1: Idempotency with Race Condition

### 目的

Race Conditionによる2重課金を**実際に再現**し、SETNXで修正する。

---

### Step 1: 非冪等実装（バグあり）

<details>
<summary><strong>📱 実装コードを表示</strong></summary>

```python
# app.py
from flask import Flask, request, jsonify
import redis
import time

app = Flask(__name__)
r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# グローバル変数で残高管理（簡易化）
user_balance = 1000

def process_payment(amount):
    """決済処理（簡易化: 3秒かかる）"""
    global user_balance
    time.sleep(3)  # 決済処理中
    user_balance -= amount
    transaction_id = f"tx_{int(time.time())}"
    return transaction_id

@app.post("/api/payment")
def create_payment():
    idempotency_key = request.json.get("idempotency_key")
    amount = request.json.get("amount")

    # ❌ バグあり: GETとSETの間にRace Condition
    existing = r.get(f"idempotency:{idempotency_key}")
    if existing:
        return {"status": "already_processed", "transaction_id": existing}

    # 決済処理
    transaction_id = process_payment(amount)

    # Idempotency Keyを保存
    r.set(f"idempotency:{idempotency_key}", transaction_id, ex=86400)

    return {"transaction_id": transaction_id, "balance": user_balance}

if __name__ == "__main__":
    app.run(port=5000)
```

</details>

**実行**:
```bash
python app.py
```

---

### Step 2: 2重課金を再現

2つのリクエストを**同時に**送信して、Race Conditionを再現します。

<details>
<summary><strong>📱 テストスクリプトを表示</strong></summary>

```bash
# test_race_condition.sh
#!/bin/bash

# 同じIdempotency Keyで2つのリクエストを同時送信
curl -X POST http://localhost:5000/api/payment \
  -H "Content-Type: application/json" \
  -d '{"idempotency_key": "key123", "amount": 100}' &

curl -X POST http://localhost:5000/api/payment \
  -H "Content-Type: application/json" \
  -d '{"idempotency_key": "key123", "amount": 100}' &

wait
```

</details>

**実行**:
```bash
chmod +x test_race_condition.sh
./test_race_condition.sh
```

**期待される結果**:
```json
// Request A
{"transaction_id": "tx_1640000000", "balance": 900}

// Request B
{"transaction_id": "tx_1640000003", "balance": 800}
// ← 2重課金！
```

**確認**:
- 残高が200減っている（100 + 100）
- 2つの異なるtransaction_idが返ってくる

---

### Step 3: SETNXで修正

<details>
<summary><strong>📱 修正コードを表示</strong></summary>

```python
@app.post("/api/payment")
def create_payment():
    idempotency_key = request.json.get("idempotency_key")
    amount = request.json.get("amount")

    # ✅ 修正: SETNXでロック取得（アトミック操作）
    lock_acquired = r.set(
        f"lock:idempotency:{idempotency_key}",
        "processing",
        nx=True,  # Not Exist: 存在しない場合のみセット
        ex=30     # 30秒後に自動削除（デッドロック防止）
    )

    if not lock_acquired:
        # 既に処理中または完了済み
        result = r.get(f"result:{idempotency_key}")
        if result:
            return {"status": "already_processed", "transaction_id": result, "balance": user_balance}
        else:
            # 処理中（別のリクエストが実行中）
            return {"status": "processing", "retry_after": 5}, 409

    try:
        # 決済処理
        transaction_id = process_payment(amount)

        # 結果を保存（24時間）
        r.set(f"result:{idempotency_key}", transaction_id, ex=86400)

        return {"status": "success", "transaction_id": transaction_id, "balance": user_balance}
    finally:
        # ロック解放
        r.delete(f"lock:idempotency:{idempotency_key}")
```

</details>

---

### Step 4: 冪等性を検証

修正後、再度テストスクリプトを実行します。

**実行**:
```bash
# Redisをクリア
redis-cli FLUSHALL

# 残高をリセット
# app.pyを再起動

# テスト実行
./test_race_condition.sh
```

**期待される結果**:
```json
// Request A
{"status": "success", "transaction_id": "tx_1640000000", "balance": 900}

// Request B
{"status": "already_processed", "transaction_id": "tx_1640000000", "balance": 900}
// ← 同じtransaction_id、残高は100のみ減少
```

**確認**:
- 残高が100のみ減っている
- 2つ目のリクエストは `already_processed`

---

### 実験レポート

```markdown
## Task 1: Idempotency実験レポート

### Before（バグあり）
- 残高: 1000 → 800（200減少）
- 2つの異なるtransaction_id

### After（SETNX修正）
- 残高: 1000 → 900（100のみ減少）
- 2つ目のリクエストは `already_processed`

### 学んだこと
- GETとSETの間にRace Conditionが発生
- SETNXでアトミック操作
- デッドロック防止に `ex=30`

### 実務での判断
- 決済APIは必ずSETNX実装
- 処理時間が30秒を超える場合は `ex` を調整
- ロックと結果を別キーで管理
```

---

## Task 2: Rate Limiting

### 目的

Fixed Windowのウィンドウ境界問題を**実際に再現**し、Sliding Windowで修正する。

---

### Step 1: Fixed Window実装（バグあり）

<details>
<summary><strong>📱 実装コードを表示</strong></summary>

```python
# app.py に追加
@app.before_request
def rate_limit():
    if request.path == "/api/data":
        user_id = request.headers.get("User-ID")
        key = f"rate_limit:{user_id}:{int(time.time() / 60)}"

        count = r.incr(key)
        r.expire(key, 60)

        if count > 100:
            return {"error": "Too Many Requests"}, 429

@app.get("/api/data")
def get_data():
    return {"data": "sample"}
```

</details>

---

### Step 2: ウィンドウ境界攻撃を再現

ウィンドウ境界（9:00:59 → 9:01:00）で大量リクエストを送信します。

<details>
<summary><strong>📱 攻撃スクリプトを表示</strong></summary>

```bash
# test_window_boundary.sh
#!/bin/bash

# 現在の分の終わり（例: 9:00:59）を待つ
while [ $(date +%S) -lt 58 ]; do
    sleep 0.1
done

echo "9:00:59 - Sending 100 requests..."
for i in {1..100}; do
    curl -s -H "User-ID: attacker" http://localhost:5000/api/data > /dev/null &
done

# 9:01:00まで待つ
sleep 2

echo "9:01:00 - Sending 100 requests..."
for i in {1..100}; do
    curl -s -H "User-ID: attacker" http://localhost:5000/api/data > /dev/null &
done

wait
echo "Total: 200 requests in 2 seconds"
```

</details>

**実行**:
```bash
chmod +x test_window_boundary.sh
./test_window_boundary.sh
```

**期待される結果**:
- 200リクエストすべて成功（429エラーなし）
- 2秒間で200リクエスト = レート制限突破

---

### Step 3: Sliding Windowで修正

<details>
<summary><strong>📱 修正コードを表示</strong></summary>

```python
import time

@app.before_request
def rate_limit_sliding_window():
    if request.path == "/api/data":
        user_id = request.headers.get("User-ID")
        key = f"rate_limit_sliding:{user_id}"
        now = time.time()
        window = 60
        limit = 100

        # Lua scriptでアトミック実行
        lua_script = """
        local key = KEYS[1]
        local now = tonumber(ARGV[1])
        local window = tonumber(ARGV[2])
        local limit = tonumber(ARGV[3])

        -- 古いエントリを削除（60秒より前）
        redis.call('ZREMRANGEBYSCORE', key, 0, now - window)

        -- 過去60秒のカウント
        local count = redis.call('ZCARD', key)

        if count >= limit then
            return 0  -- レート超過
        end

        -- 新しいエントリ追加
        redis.call('ZADD', key, now, now)
        redis.call('EXPIRE', key, window)

        return 1  -- 許可
        """

        allowed = r.eval(lua_script, 1, key, now, window, limit)

        if not allowed:
            return {"error": "Too Many Requests", "retry_after": window}, 429
```

</details>

---

### Step 4: 攻撃が防げることを検証

修正後、再度攻撃スクリプトを実行します。

**実行**:
```bash
# Redisをクリア
redis-cli FLUSHALL

# テスト実行
./test_window_boundary.sh
```

**期待される結果**:
- 100リクエストは成功
- 101リクエスト目以降は `429 Too Many Requests`
- 2秒間で100リクエストのみ許可

---

### 実験レポート

```markdown
## Task 2: Rate Limiting実験レポート

### Before（Fixed Window）
- 9:00:59: 100 requests ✅
- 9:01:00: 100 requests ✅
- Total: 200 requests in 2 seconds ❌

### After（Sliding Window）
- 9:00:59: 100 requests ✅
- 9:01:00: 0 requests（429 Too Many Requests）❌
- Total: 100 requests in 60 seconds ✅

### 学んだこと
- Fixed Windowはウィンドウ境界で2倍のリクエストを許可
- Sliding Windowはウィンドウが滑るため、境界問題がない
- Lua scriptでアトミック実行

### 実務での判断
- 本番環境でFixed Windowは使用禁止
- Sliding WindowまたはToken Bucket推奨
- バースト対応が必要ならToken Bucket
```

---

## Task 3: JWT + Refresh Token

### 目的

JWTの無効化問題を**実際に再現**し、Refresh Token Rotationで修正する。

---

### Step 1: JWT only実装（無効化できない）

<details>
<summary><strong>📱 実装コードを表示</strong></summary>

```python
import jwt
import uuid

SECRET_KEY = "your-secret-key"

@app.post("/api/login")
def login():
    username = request.json.get("username")
    password = request.json.get("password")

    # 簡易認証（実際はDB検証）
    if username == "user" and password == "pass":
        # ❌ バグあり: 7日間有効、無効化できない
        token = jwt.encode({
            "user_id": 123,
            "email": "user@example.com",
            "exp": time.time() + 7*86400
        }, SECRET_KEY, algorithm="HS256")

        return {"token": token}
    return {"error": "Invalid credentials"}, 401

@app.post("/api/logout")
def logout():
    # ❌ 何もしない（無効化できない）
    return {"message": "Logged out"}

@app.get("/api/user/me")
def get_user():
    auth_header = request.headers.get("Authorization")
    if not auth_header:
        return {"error": "Unauthorized"}, 401

    token = auth_header.replace("Bearer ", "")
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        return {"user_id": payload["user_id"], "email": payload["email"]}
    except:
        return {"error": "Invalid token"}, 401
```

</details>

---

### Step 2: ログアウト後もアクセスできることを確認

<details>
<summary><strong>📱 テストスクリプトを表示</strong></summary>

```bash
# test_jwt_logout.sh
#!/bin/bash

# ログイン
echo "1. Login..."
TOKEN=$(curl -s -X POST http://localhost:5000/api/login \
  -H "Content-Type: application/json" \
  -d '{"username": "user", "password": "pass"}' | jq -r '.token')

echo "Token: $TOKEN"

# ユーザー情報取得（成功）
echo -e "\n2. Get user info (before logout)..."
curl -s -X GET http://localhost:5000/api/user/me \
  -H "Authorization: Bearer $TOKEN" | jq

# ログアウト
echo -e "\n3. Logout..."
curl -s -X POST http://localhost:5000/api/logout \
  -H "Authorization: Bearer $TOKEN" | jq

# ログアウト後もアクセス可能（バグ）
echo -e "\n4. Get user info (after logout) - Should fail but succeeds..."
curl -s -X GET http://localhost:5000/api/user/me \
  -H "Authorization: Bearer $TOKEN" | jq
```

</details>

**実行**:
```bash
chmod +x test_jwt_logout.sh
./test_jwt_logout.sh
```

**期待される結果**:
```json
1. Login...
Token: eyJhbGc...

2. Get user info (before logout)...
{"user_id": 123, "email": "user@example.com"}

3. Logout...
{"message": "Logged out"}

4. Get user info (after logout) - Should fail but succeeds...
{"user_id": 123, "email": "user@example.com"}
// ← ログアウト後もアクセス可能！
```

---

### Step 3: Refresh Token Rotationで修正

<details>
<summary><strong>📱 修正コードを表示</strong></summary>

```python
import json

@app.post("/api/login")
def login():
    username = request.json.get("username")
    password = request.json.get("password")

    if username == "user" and password == "pass":
        # ✅ Access Token（短期: 15分）
        access_token = jwt.encode({
            "user_id": 123,
            "email": "user@example.com",
            "exp": time.time() + 900  # 15分
        }, SECRET_KEY, algorithm="HS256")

        # ✅ Refresh Token（長期: 7日、Redisで管理）
        refresh_token = str(uuid.uuid4())
        r.set(
            f"refresh:{refresh_token}",
            json.dumps({
                "user_id": 123,
                "family_id": str(uuid.uuid4()),
                "created_at": time.time()
            }),
            ex=7*86400
        )

        return {
            "access_token": access_token,
            "refresh_token": refresh_token,
            "expires_in": 900
        }
    return {"error": "Invalid credentials"}, 401

@app.post("/api/refresh")
def refresh():
    refresh_token = request.json.get("refresh_token")

    # Refresh Token検証
    data_json = r.get(f"refresh:{refresh_token}")
    if not data_json:
        return {"error": "Invalid refresh token"}, 401

    data = json.loads(data_json)

    # ✅ 古いRefresh Tokenを即座に削除（Rotation）
    r.delete(f"refresh:{refresh_token}")

    # 新しいAccess Token発行
    access_token = jwt.encode({
        "user_id": data["user_id"],
        "exp": time.time() + 900
    }, SECRET_KEY)

    # ✅ 新しいRefresh Token発行（Rotation）
    new_refresh_token = str(uuid.uuid4())
    r.set(
        f"refresh:{new_refresh_token}",
        json.dumps({
            "user_id": data["user_id"],
            "family_id": data["family_id"],  # 同じFamily ID
            "created_at": time.time()
        }),
        ex=7*86400
    )

    return {
        "access_token": access_token,
        "refresh_token": new_refresh_token,
        "expires_in": 900
    }

@app.post("/api/logout")
def logout():
    refresh_token = request.json.get("refresh_token")

    # ✅ Refresh Tokenを削除（無効化）
    r.delete(f"refresh:{refresh_token}")

    return {"message": "Logged out"}
```

</details>

---

### Step 4: 再利用検知を検証

<details>
<summary><strong>📱 テストスクリプトを表示</strong></summary>

```bash
# test_refresh_rotation.sh
#!/bin/bash

# ログイン
echo "1. Login..."
RESPONSE=$(curl -s -X POST http://localhost:5000/api/login \
  -H "Content-Type: application/json" \
  -d '{"username": "user", "password": "pass"}')

ACCESS_TOKEN=$(echo $RESPONSE | jq -r '.access_token')
REFRESH_TOKEN=$(echo $RESPONSE | jq -r '.refresh_token')

echo "Access Token: ${ACCESS_TOKEN:0:50}..."
echo "Refresh Token: $REFRESH_TOKEN"

# ユーザー情報取得（成功）
echo -e "\n2. Get user info (with access token)..."
curl -s -X GET http://localhost:5000/api/user/me \
  -H "Authorization: Bearer $ACCESS_TOKEN" | jq

# ログアウト
echo -e "\n3. Logout..."
curl -s -X POST http://localhost:5000/api/logout \
  -H "Content-Type: application/json" \
  -d "{\"refresh_token\": \"$REFRESH_TOKEN\"}" | jq

# Refresh Token削除されているか確認
echo -e "\n4. Try to refresh (should fail)..."
curl -s -X POST http://localhost:5000/api/refresh \
  -H "Content-Type: application/json" \
  -d "{\"refresh_token\": \"$REFRESH_TOKEN\"}" | jq

# Access Tokenは15分後に失効（今は有効）
echo -e "\n5. Access token still valid for 15 minutes..."
curl -s -X GET http://localhost:5000/api/user/me \
  -H "Authorization: Bearer $ACCESS_TOKEN" | jq
```

</details>

**実行**:
```bash
chmod +x test_refresh_rotation.sh
./test_refresh_rotation.sh
```

**期待される結果**:
```json
1. Login...
Access Token: eyJhbGc...
Refresh Token: a1b2c3d4-...

2. Get user info (with access token)...
{"user_id": 123, "email": "user@example.com"}

3. Logout...
{"message": "Logged out"}

4. Try to refresh (should fail)...
{"error": "Invalid refresh token"}
// ← Refresh Tokenが無効化されている

5. Access token still valid for 15 minutes...
{"user_id": 123, "email": "user@example.com"}
// ← Access Tokenは15分後に失効
```

---

### 実験レポート

```markdown
## Task 3: JWT + Refresh Token実験レポート

### Before（JWT only）
- ログアウト後もトークン有効（7日間）
- 無効化不可

### After（JWT + Refresh Token）
- Refresh Token削除で無効化可能
- Access Tokenは15分で失効
- Rotationで再利用を防止

### 学んだこと
- JWTはステートレスで無効化できない
- Access Token（短期）+ Refresh Token（長期）で解決
- Rotationで古いトークンを削除

### 実務での判断
- マイクロサービス環境: JWT + Refresh Token
- ログアウト必須: Refresh TokenをRedisで管理
- Access Token: 15分、Refresh Token: 7日
```

---

## AI Code Review プロンプト

実装したコードを、AIに貼り付けてレビューしてもらいましょう。

### プロンプト1: Idempotency実装レビュー

```
あなたはシニアバックエンドエンジニアです。以下のコードをレビューし、改善点を指摘してください。

【コード】
[Task 1のStep 3のコードを貼り付け]

【レビュー観点】
1. Race Conditionは防げていますか？
2. デッドロック対策は適切ですか？
3. ロックと結果の管理は正しいですか？
4. エッジケース（処理時間が30秒を超える場合）は考慮されていますか？
5. パフォーマンスの問題はありますか？

【段階的なレビュー】
- 良い点を3つ挙げてください
- 改善点を3つ挙げてください
- 実務で追加すべき機能（ロギング、メトリクス、アラート）を提案してください
```

---

### プロンプト2: Rate Limiting実装レビュー

```
あなたはシニアバックエンドエンジニアです。以下のコードをレビューし、改善点を指摘してください。

【コード】
[Task 2のStep 3のコードを貼り付け]

【レビュー観点】
1. ウィンドウ境界問題は解決されていますか？
2. Lua scriptのアトミック性は保証されていますか？
3. ZSETのメモリ使用量は問題になりますか？
4. 複数ユーザーでスケールしますか？
5. レート制限超過時のレスポンスは適切ですか？

【段階的なレビュー】
- 良い点を3つ挙げてください
- 改善点を3つ挙げてください
- Token Bucketとの比較で、どちらを選ぶべきか提案してください
```

---

### プロンプト3: JWT + Refresh Token実装レビュー

```
あなたはシニアバックエンドエンジニアです。以下のコードをレビューし、改善点を指摘してください。

【コード】
[Task 3のStep 3のコードを貼り付け]

【レビュー観点】
1. Refresh Token Rotationは正しく実装されていますか？
2. 再利用検知（Reuse Detection）は実装されていますか？
3. Family IDは使われていますか？
4. Access Tokenの有効期限（15分）は適切ですか？
5. XSS攻撃への対策（HttpOnly Cookie）は必要ですか？

【段階的なレビュー】
- 良い点を3つ挙げてください
- 改善点を3つ挙げてください
- 再利用検知を実装するための追加コードを提案してください
- Device Bindingを実装する場合、どの情報を使うべきか提案してください
```

---

## 成果物

以下のファイルを作成してください。

```
hands_on_results/
├── task1_idempotency_report.md
│   ├── Before（バグあり）の実行結果
│   ├── After（SETNX修正）の実行結果
│   ├── 学んだこと
│   └── 実務での判断基準
│
├── task2_rate_limiting_report.md
│   ├── Before（Fixed Window）の実行結果
│   ├── After（Sliding Window）の実行結果
│   ├── 学んだこと
│   └── 実務での判断基準
│
├── task3_jwt_refresh_report.md
│   ├── Before（JWT only）の実行結果
│   ├── After（JWT + Refresh Token）の実行結果
│   ├── 学んだこと
│   └── 実務での判断基準
│
└── ai_code_review_feedback.md
    ├── Idempotency実装のフィードバック
    ├── Rate Limiting実装のフィードバック
    └── JWT + Refresh Token実装のフィードバック
```

---

## 評価ポイント

### 1. バグを再現できたか
- 2重課金、レート制限突破、ログアウト後のアクセス

### 2. 修正が正しいか
- SETNX、Sliding Window、Refresh Token Rotation

### 3. 定量的なデータを記録したか
- リクエスト数、残高、トークン有効期限

### 4. トレードオフを理解したか
- 実装コスト、パフォーマンス、セキュリティ

### 5. AI Code Reviewを活用したか
- 改善点を指摘し、実装に反映

---

**実装したら、必ずAI Code Reviewで改善点を見つけてください。シニアエンジニアは「レビューを受けて改善する」サイクルを回します。**

**失敗から学び、修正し、検証する。これがシニアエンジニアの実務スタイルです。**
