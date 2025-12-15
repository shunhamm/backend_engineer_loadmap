# API Security & Reliability - 実践課題

## 課題1: Idempotency Keyを実装する

### 目的
冪等性を実装し、ネットワーク不安定時の2重課金を防ぐ。

### 環境構築

```bash
docker run -d --name redis -p 6379:6379 redis:latest
```

### タスク

#### Step 1: 非冪等な決済APIを作成

```python
# payment_nonidempotent.py
from flask import Flask, request, jsonify
import redis
import uuid

app = Flask(__name__)
r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# ユーザー残高（簡易実装）
r.set("user:123:balance", "10000")

@app.post("/api/payment")
def create_payment():
    user_id = request.json["user_id"]
    amount = request.json["amount"]

    # 残高確認
    balance = int(r.get(f"user:{user_id}:balance") or 0)
    if balance < amount:
        return {"error": "Insufficient balance"}, 400

    # 決済処理（トランザクションID生成）
    transaction_id = str(uuid.uuid4())

    # 残高減算
    r.decrby(f"user:{user_id}:balance", amount)

    return {"transaction_id": transaction_id, "remaining_balance": int(r.get(f"user:{user_id}:balance"))}

if __name__ == "__main__":
    app.run(port=5000)
```

#### Step 2: 2重課金を再現

```python
# test_duplicate.py
import requests
import concurrent.futures

# 同じリクエストを2回送信
def make_payment():
    response = requests.post("http://localhost:5000/api/payment", json={
        "user_id": 123,
        "amount": 1000
    })
    return response.json()

with concurrent.futures.ThreadPoolExecutor() as executor:
    results = list(executor.map(lambda _: make_payment(), range(2)))

print("Result 1:", results[0])
print("Result 2:", results[1])
# → 両方成功、残高が8000になる（本来は9000のはず）
```

#### Step 3: Idempotency Key実装

```python
# payment_idempotent.py
@app.post("/api/payment")
def create_payment():
    user_id = request.json["user_id"]
    amount = request.json["amount"]
    idempotency_key = request.headers.get("Idempotency-Key")

    if not idempotency_key:
        return {"error": "Idempotency-Key header required"}, 400

    # キー存在確認
    existing = r.get(f"idempotency:{idempotency_key}")
    if existing:
        return {"status": "already_processed", "transaction_id": existing}

    # 残高確認
    balance = int(r.get(f"user:{user_id}:balance") or 0)
    if balance < amount:
        return {"error": "Insufficient balance"}, 400

    # 決済処理
    transaction_id = str(uuid.uuid4())
    r.decrby(f"user:{user_id}:balance", amount)

    # キーを保存（24時間）
    r.set(f"idempotency:{idempotency_key}", transaction_id, ex=86400)

    return {"transaction_id": transaction_id, "remaining_balance": int(r.get(f"user:{user_id}:balance"))}
```

#### Step 4: 冪等性を確認

```python
# test_idempotent.py
import requests
import uuid

idempotency_key = str(uuid.uuid4())

# 同じキーで2回リクエスト
for i in range(2):
    response = requests.post("http://localhost:5000/api/payment",
        headers={"Idempotency-Key": idempotency_key},
        json={"user_id": 123, "amount": 1000}
    )
    print(f"Request {i+1}:", response.json())

# → 1回目: 成功、2回目: already_processed
```

### 実験レポート

```markdown
## Idempotency Key実験レポート

### 実験1: 非冪等実装
- 2回リクエストの結果:
- 残高の変化:

### 実験2: 冪等実装
- 2回リクエストの結果:
- 残高の変化:

### 考察
- Idempotency Keyの有効期限:
- 実務での適用シーン:
```

---

## 課題2: Rate Limitingを実装する

### 目的
Fixed WindowとSliding Windowの違いを体験し、DoS攻撃を防ぐ。

### タスク

#### Step 1: Fixed Window実装

```python
# rate_limit_fixed.py
import time
from flask import Flask, request, abort
import redis

app = Flask(__name__)
r = redis.Redis(host='localhost', port=6379, decode_responses=True)

@app.before_request
def rate_limit():
    user_id = request.args.get("user_id", "anonymous")
    window = int(time.time() / 60)  # 1分ごとのウィンドウ
    key = f"rate_limit:{user_id}:{window}"

    count = r.incr(key)
    r.expire(key, 60)

    if count > 10:  # 10 req/min
        abort(429, "Too Many Requests")

@app.get("/api/data")
def get_data():
    return {"message": "Success"}

if __name__ == "__main__":
    app.run(port=5000)
```

#### Step 2: ウィンドウ境界の問題を再現

```bash
# 9:00:59から10リクエスト
for i in {1..10}; do
    curl "http://localhost:5000/api/data?user_id=attacker" &
done

# 少し待って9:01:00から再度10リクエスト
sleep 2
for i in {1..10}; do
    curl "http://localhost:5000/api/data?user_id=attacker" &
done

# → 2秒間で20リクエスト成功
```

#### Step 3: Sliding Window実装

```python
# rate_limit_sliding.py
@app.before_request
def rate_limit():
    user_id = request.args.get("user_id", "anonymous")
    key = f"rate_limit:{user_id}"
    now = time.time()

    # 古いエントリ削除（60秒より前）
    r.zremrangebyscore(key, 0, now - 60)

    # 過去60秒のカウント
    count = r.zcard(key)

    if count >= 10:
        abort(429, "Too Many Requests")

    # 新しいエントリ追加
    r.zadd(key, {str(now): now})
    r.expire(key, 60)

@app.get("/api/data")
def get_data():
    return {"message": "Success"}
```

#### Step 4: Sliding Windowで攻撃を防ぐ

```bash
# 同じテストを実行
# → 10リクエスト後は429エラー
```

### 実験レポート

```markdown
## Rate Limiting実験レポート

### 実験1: Fixed Window
- 1分間のリクエスト成功数:
- ウィンドウ境界での挙動:

### 実験2: Sliding Window
- 1分間のリクエスト成功数:
- ウィンドウ境界での挙動:

### 考察
- Fixed Windowの問題点:
- Sliding Windowのメモリ使用量:
```

---

## 課題3: JWT + Refresh Tokenを実装する

### 目的
短期のAccess Tokenと長期のRefresh Tokenを組み合わせたセキュアな認証を実装する。

### タスク

#### Step 1: JWT認証実装

```python
# jwt_auth.py
from flask import Flask, request, jsonify
import jwt
import redis
import uuid
import time

app = Flask(__name__)
r = redis.Redis(host='localhost', port=6379, decode_responses=True)
SECRET_KEY = "your-secret-key"

# ログイン
@app.post("/api/login")
def login():
    username = request.json["username"]
    password = request.json["password"]

    # 簡易認証（実際はハッシュ検証）
    if password != "password":
        return {"error": "Invalid credentials"}, 401

    user_id = 123

    # Access Token（15分）
    access_token = jwt.encode({
        "user_id": user_id,
        "exp": time.time() + 900
    }, SECRET_KEY, algorithm="HS256")

    # Refresh Token（7日）
    refresh_token = str(uuid.uuid4())
    r.set(f"refresh:{refresh_token}", user_id, ex=7*86400)

    return {
        "access_token": access_token,
        "refresh_token": refresh_token
    }

# Access Token検証
@app.get("/api/me")
def get_current_user():
    token = request.headers.get("Authorization", "").replace("Bearer ", "")

    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        return {"user_id": payload["user_id"]}
    except jwt.ExpiredSignatureError:
        return {"error": "Token expired"}, 401
    except jwt.InvalidTokenError:
        return {"error": "Invalid token"}, 401

# Refresh Token使用
@app.post("/api/refresh")
def refresh():
    refresh_token = request.json["refresh_token"]

    user_id = r.get(f"refresh:{refresh_token}")
    if not user_id:
        return {"error": "Invalid refresh token"}, 401

    # 新しいAccess Token発行
    access_token = jwt.encode({
        "user_id": user_id,
        "exp": time.time() + 900
    }, SECRET_KEY)

    return {"access_token": access_token}

if __name__ == "__main__":
    app.run(port=5000)
```

#### Step 2: トークンライフサイクルをテスト

```python
# test_jwt.py
import requests
import time

# 1. ログイン
response = requests.post("http://localhost:5000/api/login", json={
    "username": "alice",
    "password": "password"
})
tokens = response.json()
access_token = tokens["access_token"]
refresh_token = tokens["refresh_token"]

print("1. Logged in")

# 2. Access Tokenで認証
response = requests.get("http://localhost:5000/api/me",
    headers={"Authorization": f"Bearer {access_token}"}
)
print("2. Current user:", response.json())

# 3. 16分待機（Access Token期限切れ）
print("3. Waiting 16 minutes...")
time.sleep(16 * 60)

# 4. Access Token期限切れ確認
response = requests.get("http://localhost:5000/api/me",
    headers={"Authorization": f"Bearer {access_token}"}
)
print("4. After 16 min:", response.json())  # Token expired

# 5. Refresh Tokenで新しいAccess Token取得
response = requests.post("http://localhost:5000/api/refresh", json={
    "refresh_token": refresh_token
})
new_access_token = response.json()["access_token"]
print("5. Refreshed access token")

# 6. 新しいAccess Tokenで認証
response = requests.get("http://localhost:5000/api/me",
    headers={"Authorization": f"Bearer {new_access_token}"}
)
print("6. Current user:", response.json())
```

### 実験レポート

```markdown
## JWT + Refresh Token実験レポート

### 実験結果
- Access Token有効期限:
- Refresh Token有効期限:
- 16分後のAccess Token:
- Refresh後のAccess Token:

### 考察
- Access Tokenを短くするメリット:
- Refresh Tokenの管理方法:
```

---

## 課題4: CORS設定を正しく実装する

### 目的
安全なCORS設定を実装し、悪意のあるサイトからのリクエストを防ぐ。

### タスク

#### Step 1: 危険なCORS設定

```python
# cors_dangerous.py
from flask import Flask

app = Flask(__name__)

@app.after_request
def add_cors_headers(response):
    response.headers["Access-Control-Allow-Origin"] = "*"
    response.headers["Access-Control-Allow-Credentials"] = "true"
    return response

@app.get("/api/user/me")
def get_current_user():
    # Cookieから認証（簡易実装）
    return {"user_id": 123, "email": "user@example.com"}

if __name__ == "__main__":
    app.run(port=5000)
```

#### Step 2: 攻撃を再現

```html
<!-- evil.html -->
<!DOCTYPE html>
<html>
<body>
  <h1>Evil Site</h1>
  <script>
    fetch('http://localhost:5000/api/user/me', {
      credentials: 'include'
    })
    .then(r => r.json())
    .then(data => {
      console.log('Stolen data:', data);
      // 攻撃者のサーバーに送信
    });
  </script>
</body>
</html>
```

#### Step 3: 正しいCORS設定

```python
# cors_secure.py
ALLOWED_ORIGINS = ["https://app.example.com", "https://admin.example.com"]

@app.after_request
def add_cors_headers(response):
    origin = request.headers.get("Origin")

    if origin in ALLOWED_ORIGINS:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Access-Control-Allow-Credentials"] = "true"
        response.headers["Access-Control-Allow-Methods"] = "GET, POST, PUT, DELETE"
        response.headers["Access-Control-Allow-Headers"] = "Content-Type, Authorization"

    return response
```

### 実験レポート

```markdown
## CORS実験レポート

### 実験1: 危険な設定
- evil.htmlからのリクエスト結果:
- セキュリティリスク:

### 実験2: 正しい設定
- 許可されたOriginからのリクエスト:
- 許可されていないOriginからのリクエスト:

### 考察
- `Access-Control-Allow-Origin: *` の問題点:
- Preflight Requestの仕組み:
```

---

## 成果物

各課題で以下のファイルを作成してください。

```
hands_on_results/
├── task1_idempotency_report.md
├── task2_rate_limiting_report.md
├── task3_jwt_refresh_report.md
└── task4_cors_report.md
```

**評価ポイント**
- 定量的なデータ（リクエスト成功数、トークン有効期限）
- セキュリティリスクを理解している
- 実務での判断基準を示せている
