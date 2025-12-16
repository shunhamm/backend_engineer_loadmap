# API Security & Reliability

## なぜ重要か：本番で起こる致命的な失敗

### Pain Point 1: 冪等性の欠如による2重課金
```
【実際の障害例】
決済API実装後、ユーザーから「同じ注文が2回課金された」とクレーム。
調査すると、モバイル回線が不安定な環境で、クライアントが自動リトライし、
サーバー側でIdempotency Keyのチェックにバグがあり、2重に処理されていた。

影響: 10万ユーザー中3,000件の2重課金、返金処理で1週間対応
```

### Pain Point 2: Rate Limitingなしでのサービスダウン
```
【実際の障害例】
ボットが1秒間に1000リクエストを送信し、APIサーバーがダウン。
Rate Limitingを実装していたが、Fixed Windowアルゴリズムで、
ウィンドウ境界で2倍のリクエストを受け付けてしまう設計ミス。

影響: 30分間の全サービス停止、売上損失500万円
```

### Pain Point 3: JWTトークン漏洩後の無力感
```
【実際の障害例】
社員が退職後も7日間、盗まれたJWTトークンでAPIアクセス可能。
ログアウト機能を実装していたが、JWTのステートレス性により無効化できず。

影響: 機密データ流出、セキュリティ監査で重大指摘
```

**これらの失敗は、設計時のトレードオフ理解不足が原因。本章ではこれらを解決する。**

---

## 1. Idempotency（冪等性）：Race Conditionとの戦い

### 典型的な失敗：GET → SET パターンの罠

<details>
<summary><strong>❌ このコードの致命的なバグは？（タップして考える）</strong></summary>

```python
@app.post("/api/payment")
def create_payment(idempotency_key: str, amount: int):
    # 既に処理済みか確認
    existing = redis.get(f"idempotency:{idempotency_key}")
    if existing:
        return {"status": "already_processed", "transaction_id": existing}

    # 決済処理
    transaction_id = process_payment(amount)

    # Idempotency Keyを保存
    redis.set(f"idempotency:{idempotency_key}", transaction_id, ex=86400)

    return {"transaction_id": transaction_id}
```

**答え**: `GET`と`SET`の間に別のリクエストが割り込むと、両方とも「まだ存在しない」と判断し、2回実行される（**Race Condition**）。

</details>

---

### Race Conditionのメカニズム（モバイル最適化図）

```mermaid
graph TD
    A[Request A: GET idempotency:key123] --> B[Redis: null を返す]
    C[Request B: GET idempotency:key123] --> D[Redis: null を返す]
    B --> E[Request A: 決済処理 $100]
    D --> F[Request B: 決済処理 $100 ← 2重課金!]
    E --> G[Request A: SET idempotency:key123]
    F --> H[Request B: SET idempotency:key123]

    style F fill:#ff6b6b
    style H fill:#ff6b6b
```

**問題**: GETとSETの間（約0.1秒）に、同じIdempotency Keyで別のリクエストが来ると、両方とも処理される。

---

<details>
<summary><strong>📚 基礎原理：冪等性とは？</strong></summary>

### 冪等性の定義
**「同じ操作を何回実行しても、結果が同じになる」**

### HTTPメソッドと冪等性

| メソッド | 冪等性 | 安全性 | 説明 |
|---------|-------|-------|------|
| GET | ○ | ○ | リソース取得（副作用なし） |
| PUT | ○ | × | リソース全体を更新（同じ内容なら同じ結果） |
| DELETE | ○ | × | リソース削除（2回目は404だが、状態は同じ） |
| POST | × | × | リソース作成（毎回新しいリソース） |
| PATCH | △ | × | 一部更新（実装次第） |

### Natural Idempotency の例

```sql
-- PUT: 冪等（何度実行しても同じ）
UPDATE users SET email = 'new@example.com' WHERE id = 123;

-- POST: 非冪等（実行するたびに新しいレコード）
INSERT INTO orders (user_id, amount) VALUES (123, 10000);

-- UPSERT: 冪等にする方法
INSERT INTO orders (id, user_id, amount) VALUES (456, 123, 10000)
ON CONFLICT (id) DO UPDATE SET amount = EXCLUDED.amount;
```

</details>

---

### ✅ 正しい実装：Atomic操作（SETNX）

```python
@app.post("/api/payment")
def create_payment(idempotency_key: str, amount: int):
    # SETNXでロック取得（キーが存在しない場合のみセット）
    lock_acquired = redis.set(
        f"lock:idempotency:{idempotency_key}",
        "processing",
        nx=True,  # Not Exist: 存在しない場合のみセット（アトミック操作）
        ex=30     # 30秒後に自動削除（デッドロック防止）
    )

    if not lock_acquired:
        # 既に処理中または完了済み
        result = redis.get(f"result:{idempotency_key}")
        if result:
            return {"status": "already_processed", "transaction_id": result}
        else:
            # 処理中（別のリクエストが実行中）
            return {"status": "processing", "retry_after": 5}, 409

    try:
        # 決済処理
        transaction_id = process_payment(amount)

        # 結果を保存（24時間）
        redis.set(f"result:{idempotency_key}", transaction_id, ex=86400)

        return {"status": "success", "transaction_id": transaction_id}
    finally:
        # ロック解放
        redis.delete(f"lock:idempotency:{idempotency_key}")
```

**重要ポイント**:
1. `nx=True` で **Check-and-Set をアトミックに実行**（Race Condition防止）
2. `ex=30` で **デッドロック防止**（異常終了時も自動解放）
3. ロック（`lock:{key}`）と結果（`result:{key}`）を **別キーで管理**

---

### トレードオフ：冪等性実装の選択肢

| 実装方法 | 実装コスト | 保証レベル | スループット | デッドロック対策 | 適用シーン |
|---------|----------|----------|------------|---------------|-----------|
| **Idempotency Key (SETNX)** | 高い | 完全 | 中（ロック待ち） | 自動（TTL） | 決済、重要API |
| Natural Idempotency (UPSERT) | 低い | 完全 | 高い | 不要 | PUT/DELETE |
| データベーストランザクション | 中 | 完全 | 低い | DB依存 | 在庫管理 |
| なし | 最低 | なし | 最高 | 不要 | 読み取り専用 |

<details>
<summary><strong>💡 クイズ: デッドロック対策で `ex=30` を設定したが、決済処理が35秒かかる場合は？</strong></summary>

**答え**: ロックが自動解放され、別のリクエストが処理を開始し、2重実行される。

**対策**:
1. `ex` の値を処理時間の2倍に設定（例: `ex=70`）
2. 処理中にTTLを延長（Lua scriptで `EXPIRE` を定期実行）
3. 処理時間が長い場合、非同期ジョブに切り替え

</details>

---

## 2. Rate Limiting（レート制限）：ウィンドウ境界の罠

### 典型的な失敗：Fixed Windowの致命的欠陥

```python
# ❌ この実装では攻撃を防げない
@app.before_request
def rate_limit():
    user_id = request.headers.get("User-ID")
    key = f"rate_limit:{user_id}:{int(time.time() / 60)}"

    count = redis.incr(key)
    redis.expire(key, 60)

    if count > 100:
        abort(429, "Too Many Requests")
```

**問題**: ウィンドウ境界で2倍のリクエストが可能

```
9:00:59 → 100リクエスト（許可）
9:01:00 → カウンターリセット
9:01:00 → 100リクエスト（許可）
---------------------------------
→ 2秒間で200リクエスト成功
```

---

### Fixed Windowの問題（モバイル最適化図）

```mermaid
graph TD
    A["9:00:00 - 9:00:59<br/>Window 1<br/>100 requests"] --> B["9:00:59<br/>100 requests<br/>✅ Allowed"]
    B --> C["9:01:00<br/>Window 2 starts<br/>Counter resets"]
    C --> D["9:01:00<br/>100 requests<br/>✅ Allowed"]
    D --> E["結果: 2秒間で<br/>200 requests<br/>❌ Rate limit突破"]

    style E fill:#ff6b6b
```

---

<details>
<summary><strong>📚 基礎原理：Rate Limitingアルゴリズム</strong></summary>

### 1. Fixed Window（固定ウィンドウ）
- 実装: 簡単
- 精度: 低い
- メモリ: 低い
- 適用: プロトタイプのみ

### 2. Sliding Window（スライディングウィンドウ）
- 実装: 普通
- 精度: 高い
- メモリ: 普通
- 適用: 一般的なAPI

### 3. Token Bucket（トークンバケット）
- 実装: 難しい
- 精度: 最高
- メモリ: 低い
- バースト対応: ○
- 適用: バースト許容が必要なAPI

### 4. Leaky Bucket（リーキーバケット）
- 実装: 難しい
- 精度: 最高
- メモリ: 低い
- バースト対応: ×
- 適用: 一定レート保証が必要なAPI

</details>

---

### ✅ 正しい実装：Sliding Window

```python
def rate_limit_sliding_window(user_id, limit=100, window=60):
    key = f"rate_limit:{user_id}"
    now = time.time()

    # Lua scriptでアトミックに実行（Race Condition防止）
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

    allowed = redis.eval(lua_script, 1, key, now, window, limit)

    if not allowed:
        abort(429, {
            "error": "Too Many Requests",
            "retry_after": window
        })
```

**重要ポイント**:
1. **ZSET（Sorted Set）** で過去60秒のリクエストタイムスタンプを保存
2. **Lua script** でアトミック実行（ZREMRANGEBYSCORE → ZCARD → ZADD）
3. **ウィンドウが滑る**ため、境界問題がない

---

### ✅ 応用実装：Token Bucket（バースト対応）

```mermaid
graph TD
    A[バケット容量100] --> B{トークンあり?}
    B -->|Yes| C[リクエスト許可<br/>トークン -1]
    B -->|No| D[429 Too Many<br/>Requests]
    C --> E[毎秒10トークン<br/>補充]
    E --> A

    style D fill:#ff6b6b
    style C fill:#51cf66
```

```python
def rate_limit_token_bucket(user_id, capacity=100, refill_rate=10):
    key = f"rate_limit:{user_id}"

    # 前回のトークン数と時刻を取得
    data = redis.hgetall(key)
    if data:
        tokens = float(data.get(b'tokens', capacity))
        last_refill = float(data.get(b'last_refill', time.time()))
    else:
        tokens = capacity
        last_refill = time.time()

    # トークン補充
    now = time.time()
    elapsed = now - last_refill
    tokens = min(capacity, tokens + elapsed * refill_rate)

    if tokens < 1:
        return False  # レート超過

    # トークン消費
    tokens -= 1
    redis.hset(key, mapping={'tokens': tokens, 'last_refill': now})
    redis.expire(key, 60)

    return True
```

**メリット**: 一時的なバーストを許容（例: ページ読み込み時の複数APIコール）

---

### トレードオフ：Rate Limitingアルゴリズム比較

| アルゴリズム | 精度 | 実装複雑度 | メモリ | バースト対応 | RTT | 適用シーン |
|------------|------|----------|-------|-----------|-----|-----------|
| **Fixed Window** | 低い | 簡単 | 低い | × | 1 | プロトタイプ |
| **Sliding Window** | 高い | 普通 | 普通 | × | 1（Lua） | 一般的なAPI |
| **Token Bucket** | 最高 | 難しい | 低い | ○ | 1 | バースト許容 |

<details>
<summary><strong>💡 クイズ: 本番環境で、どのアルゴリズムを選ぶべきか？</strong></summary>

**状況**:
- SPA（Single Page Application）で、初回ロード時に5つのAPIを同時呼び出し
- 通常時は1分間に10リクエスト程度
- 悪意のあるボットを防ぎたい

**選択肢**:
1. Fixed Window
2. Sliding Window
3. Token Bucket

**答え**: **3. Token Bucket**

**理由**:
- 初回ロード時のバーストを許容（5リクエスト同時）
- 通常時は低レート（1分10リクエスト）で補充
- ボット攻撃（連続リクエスト）は防げる

**設定例**:
- `capacity=10`（バースト許容）
- `refill_rate=0.17`（1分間に10トークン = 10/60秒）

</details>

---

## 3. JWT vs Session：ステートレスの代償

### 典型的な失敗：JWT無効化の無力感

```python
# ❌ ログアウトしても何も起こらない
@app.post("/api/logout")
def logout():
    # 何もしない（JWTはステートレスなので無効化できない）
    return {"message": "Logged out"}
```

**問題**:
- 社員が退職後も7日間トークンが有効
- トークンが漏洩しても無効化できない
- ログアウトが意味をなさない

---

### JWT vs Session フロー比較（モバイル最適化図）

```mermaid
graph TD
    A[Session認証] --> B[POST /login]
    B --> C[Server: Session ID生成]
    C --> D[Redis: session:abc123 保存]
    D --> E[Client: Cookie受信]
    E --> F[GET /api/user]
    F --> G[Redis: session:abc123 検証]
    G --> H{有効?}
    H -->|Yes| I[200 OK]
    H -->|No| J[401 Unauthorized]

    K[JWT認証] --> L[POST /login]
    L --> M[Server: JWT生成署名]
    M --> N[Client: JWT保存]
    N --> O[GET /api/user]
    O --> P[Server: JWT署名検証<br/>Redis不要]
    P --> Q{有効?}
    Q -->|Yes| R[200 OK]
    Q -->|No| S[401 Unauthorized]

    style G fill:#ffd43b
    style P fill:#51cf66
    style J fill:#ff6b6b
    style S fill:#ff6b6b
```

---

<details>
<summary><strong>📚 基礎原理：JWT構造とステートレス性</strong></summary>

### JWTの構造

```
header.payload.signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJ1c2VyX2lkIjoxMjMsImV4cCI6MTY0MDAwMDAwMH0.
7Hd8f9h3k2j1d9s8a7g6h5j4k3l2m1n0
```

**Header**:
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload**:
```json
{
  "user_id": 123,
  "email": "user@example.com",
  "exp": 1640000000,  // 有効期限（UNIX timestamp）
  "iat": 1639990000   // 発行時刻
}
```

**Signature**:
```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret_key
)
```

### ステートレス性とは

- **Session**: サーバーがRedisで状態を保持（ステートフル）
- **JWT**: サーバーは署名検証のみ、状態を持たない（ステートレス）

**ステートレスのメリット**:
- Redisアクセス不要（高速）
- スケールアウト容易（サーバー間で状態共有不要）

**ステートレスのデメリット**:
- 無効化できない（Redisに状態がないため）
- トークン漏洩時に対処不可

</details>

---

### ✅ 正しい実装：Access Token + Refresh Token

```python
# Access Token: 短期（15分）
@app.post("/api/login")
def login(username: str, password: str):
    user = authenticate(username, password)
    if not user:
        return {"error": "Invalid credentials"}, 401

    # Access Token（短期: 15分）
    access_token = jwt.encode({
        "user_id": user.id,
        "email": user.email,
        "exp": time.time() + 900  # 15分
    }, SECRET_KEY, algorithm="HS256")

    # Refresh Token（長期: 7日、Redisで管理）
    refresh_token = str(uuid.uuid4())
    redis.set(
        f"refresh:{refresh_token}",
        json.dumps({
            "user_id": user.id,
            "family_id": str(uuid.uuid4()),  # Token Family（再利用検知用）
            "created_at": time.time()
        }),
        ex=7*86400  # 7日
    )

    return {
        "access_token": access_token,
        "refresh_token": refresh_token,
        "expires_in": 900
    }


# Refresh Token Rotation（再利用検知）
@app.post("/api/refresh")
def refresh_token(refresh_token: str):
    # Refresh Token検証
    data_json = redis.get(f"refresh:{refresh_token}")
    if not data_json:
        return {"error": "Invalid refresh token"}, 401

    data = json.loads(data_json)

    # 古いRefresh Tokenを即座に削除（再利用防止）
    redis.delete(f"refresh:{refresh_token}")

    # 新しいAccess Token発行
    access_token = jwt.encode({
        "user_id": data["user_id"],
        "exp": time.time() + 900
    }, SECRET_KEY)

    # 新しいRefresh Token発行（Rotation）
    new_refresh_token = str(uuid.uuid4())
    redis.set(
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


# ログアウト（Refresh Token無効化）
@app.post("/api/logout")
def logout(refresh_token: str):
    # Refresh Tokenを削除
    redis.delete(f"refresh:{refresh_token}")

    # Access Tokenは15分後に自動失効
    return {"message": "Logged out"}
```

**重要ポイント**:
1. **Access Token**: 短期（15分）、無効化不可だが被害は最小限
2. **Refresh Token**: 長期（7日）、Redisで管理、即座に無効化可能
3. **Rotation**: Refresh Token使用時に新しいトークンを発行、古いトークンを削除
4. **Family ID**: 再利用検知（同じRefresh Tokenが2回使われたら全トークン無効化）

---

### 再利用検知（Refresh Token Reuse Detection）

```python
@app.post("/api/refresh")
def refresh_token(refresh_token: str):
    data_json = redis.get(f"refresh:{refresh_token}")

    if not data_json:
        # Refresh Tokenが存在しない
        # → 既に使用済み（Rotation済み）or 不正なトークン

        # 再利用を疑う: Family ID で全トークンを無効化
        # （本来は family_id でRedisを検索して削除するが、簡略化）
        return {"error": "Token reuse detected. All sessions invalidated."}, 401

    # 通常のRotation処理
    # ...
```

**攻撃シナリオ**:
1. 攻撃者がRefresh Tokenを盗む
2. 攻撃者がRefresh Tokenを使用 → 新しいトークンを取得
3. 正規ユーザーが古いRefresh Tokenを使用 → **再利用検知**
4. 全トークンを無効化 → 攻撃者のセッションも切断

---

### トレードオフ：認証方式の選択

| 方式 | ステート | スケーラビリティ | 無効化 | ストレージ | RTT | 適用シーン |
|------|---------|--------------|-------|----------|-----|-----------|
| **Session** | ステートフル | 普通（Redis必要） | 即座 | Redis | 2（検証+取得） | モノリス |
| **JWT** | ステートレス | 高い | 困難 | なし | 0 | マイクロサービス |
| **JWT + Refresh** | ハイブリッド | 高い | 可能 | Redis | 0（Access）<br/>2（Refresh） | 推奨 |

---

### 意思決定ツリー：認証方式の選定（モバイル最適化図）

```mermaid
graph TD
    A[認証方式を選ぶ] --> B{マイクロサービス?}
    B -->|Yes| C{無効化が必要?}
    B -->|No| D[Session<br/>Redis必須]

    C -->|Yes| E[JWT + Refresh Token<br/>推奨]
    C -->|No| F[JWT のみ<br/>短期有効期限15分]

    D --> G{スケールアウト予定?}
    G -->|Yes| H[Session + Redis<br/>Sticky Session]
    G -->|No| I[Session<br/>インメモリ]

    F --> J{リフレッシュ必要?}
    J -->|Yes| E
    J -->|No| K[Access Token 15分のみ<br/>再ログイン必要]

    style E fill:#51cf66
    style K fill:#ffd43b
```

<details>
<summary><strong>💡 クイズ: この状況でどの認証方式を選ぶ？</strong></summary>

**状況**:
- 5つのマイクロサービス
- ログアウト機能必須
- 月間1億リクエスト
- トークン漏洩時に即座に無効化したい

**選択肢**:
1. Session（Redis）
2. JWT（15分有効期限）
3. JWT + Refresh Token + Rotation

**答え**: **3. JWT + Refresh Token + Rotation**

**理由**:
- **マイクロサービス** → JWTでステートレス（Redisアクセス不要）
- **ログアウト必須** → Refresh TokenをRedisで管理
- **即座に無効化** → Refresh Token削除で対応（Access Tokenは15分で失効）
- **高トラフィック** → Access Token検証はRedis不要で高速

**トレードオフ**:
- 実装複雑度: 高い（Rotation、再利用検知）
- セキュリティ: 最高
- パフォーマンス: 高い（Access Token検証は署名のみ）

</details>

---

## 4. APIバージョニング：破壊的変更の回避

### 典型的な失敗：既存クライアントが壊れる

```json
// ❌ 変更前（v1）
GET /api/user/123

{
  "id": 123,
  "name": "Alice Smith"
}

// ❌ 変更後（v1を上書き）
GET /api/user/123

{
  "id": 123,
  "first_name": "Alice",
  "last_name": "Smith"
}
```

**影響**:
- 旧バージョンのアプリが `name` フィールドを参照 → エラー
- 数万ユーザーがアプリを使えない
- AppStore審査中の新バージョンは1週間後にリリース予定

---

<details>
<summary><strong>📚 基礎原理：破壊的変更とは？</strong></summary>

### 破壊的変更の判定

| 変更内容 | 破壊的? | 理由 |
|---------|--------|------|
| 新しいフィールドを追加 | × | クライアントは無視できる |
| 既存フィールドを削除 | ○ | クライアントがエラーになる |
| フィールド名を変更 | ○ | 削除と同じ |
| デフォルト値を変更 | ○ | 動作が変わる |
| 配列 → ページネーションオブジェクト | ○ | 型が変わる |
| 必須フィールドを追加（POST） | ○ | クライアントが送信できない |

### 非破壊的な変更例

```json
// ✅ フィールド追加（互換性あり）
{
  "id": 123,
  "name": "Alice Smith",
  "age": 25  // 新フィールド（クライアントは無視できる）
}
```

</details>

---

### ✅ 正しい実装：URLバージョニング

```python
# v1（既存）
@app.get("/v1/user/{user_id}")
def get_user_v1(user_id: int):
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    return {
        "id": user.id,
        "name": f"{user.first_name} {user.last_name}"  # 互換性維持
    }

# v2（新バージョン）
@app.get("/v2/user/{user_id}")
def get_user_v2(user_id: int):
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    return {
        "id": user.id,
        "first_name": user.first_name,
        "last_name": user.last_name
    }
```

**廃止予定の告知**:
```python
@app.get("/v1/user/{user_id}")
def get_user_v1(user_id: int):
    # Deprecation警告ヘッダー
    headers = {
        "X-API-Deprecated": "true",
        "X-API-Sunset": "2025-12-31",  # 廃止予定日
        "Link": "</v2/user>; rel=\"successor-version\""
    }

    # レスポンス
    return JSONResponse(content={...}, headers=headers)
```

---

### バージョニング方式の比較

| 方式 | 例 | 明示性 | キャッシュ | デバッグ | 推奨 |
|------|---|-------|----------|---------|-----|
| **URL Path** | `/v1/users`, `/v2/users` | 高い | 容易 | 容易 | ○ |
| Query Parameter | `/users?version=1` | 普通 | 困難 | 普通 | △ |
| Header | `Accept: application/vnd.api.v1+json` | 低い | 困難 | 困難 | × |

**推奨**: URL Path（`/v1/users`）が最も明示的でデバッグしやすい

---

## まとめ：シニアエンジニアの判断基準

### 1. 冪等性は重要APIで必須
- **決済、在庫減算、ポイント付与** → **SETNX でRace Condition防止**
- 実装コストは高いが、2重課金のリスクを回避

### 2. Rate Limitingはアルゴリズム選定が鍵
- **一般的なAPI** → Sliding Window
- **バースト許容** → Token Bucket
- **Fixed Windowは本番で使用禁止**（ウィンドウ境界問題）

### 3. JWT vs Session はアーキテクチャ次第
- **モノリス** → Session
- **マイクロサービス** → JWT + Refresh Token
- **無効化必須** → Session または JWT + Refresh Token

### 4. JWTの有効期限は短く
- Access Token: **15分**
- Refresh Token: **7日**
- Rotation で再利用を防ぐ

### 5. APIバージョニングはURL Pathで
- `/v1/users`, `/v2/users`
- 廃止予定は `X-API-Sunset` ヘッダーで通知

---

## AI Mentor プロンプト

このセクションをChatGPT/Claude等のAIに貼り付けて、対話形式で理解を深めてください。

### プロンプト1: Race Conditionの理解を確認

```
あなたはシニアバックエンドエンジニアです。私がRace Conditionについて理解できているか、Socratic Methodで確認してください。

以下のコードを見せますので、段階的に質問してください。

【コード】
@app.post("/api/payment")
def create_payment(idempotency_key: str, amount: int):
    existing = redis.get(f"idempotency:{idempotency_key}")
    if existing:
        return {"status": "already_processed"}

    transaction_id = process_payment(amount)
    redis.set(f"idempotency:{idempotency_key}", transaction_id)
    return {"transaction_id": transaction_id}

【質問の進め方】
1. 「このコードで、2つのリクエストが同時に来たらどうなりますか？」
2. 「GETとSETの間に何が起こる可能性がありますか？」
3. 「では、どう修正すればRace Conditionを防げますか？」
4. 「SETNXの `nx=True` と `ex=30` は、それぞれ何のためですか？」

私が間違った回答をした場合、ヒントを出して再度考えさせてください。
正解した場合、なぜその解決策が有効なのか、トレードオフを説明してください。
```

---

### プロンプト2: Rate Limitingアルゴリズムの選定

```
あなたはシニアバックエンドエンジニアです。以下のシナリオに対して、最適なRate Limitingアルゴリズムを選定する判断力を養成してください。

【シナリオ】
- SPA（Single Page Application）
- 初回ロード時に5つのAPIを同時呼び出し
- 通常時は1分間に10リクエスト程度
- 悪意のあるボットを防ぎたい

【質問】
1. 「Fixed Window、Sliding Window、Token Bucketの中から、どれを選びますか？」
2. 「なぜそのアルゴリズムを選びましたか？他の選択肢のデメリットは？」
3. 「Token Bucketの `capacity` と `refill_rate` は、どう設定しますか？」
4. 「初回ロード時のバーストを許容しつつ、ボット攻撃を防ぐ設定を提案してください。」

私が回答した後、以下を確認してください：
- トレードオフを考慮しているか
- 定量的な根拠があるか（例: "capacity=10"の理由）
- 攻撃シナリオを想定しているか
```

---

### プロンプト3: JWT vs Session の意思決定

```
あなたはシニアバックエンドエンジニアです。以下の条件で、認証方式を選定する意思決定プロセスを教えてください。

【条件】
- 5つのマイクロサービス
- ログアウト機能必須
- 月間1億リクエスト
- トークン漏洩時に即座に無効化したい

【質問】
1. 「Session、JWT、JWT + Refresh Tokenの中から、どれを選びますか？」
2. 「それぞれの選択肢のメリット・デメリットを説明してください。」
3. 「JWT + Refresh Tokenを選んだ場合、Access Tokenの有効期限は何分にしますか？理由は？」
4. 「Refresh Token Rotationとは何ですか？なぜ必要ですか？」
5. 「再利用検知（Reuse Detection）の仕組みを説明してください。」

私が回答した後、以下を確認してください：
- ステートレス性のメリットを理解しているか
- 無効化の仕組みを理解しているか
- セキュリティとパフォーマンスのトレードオフを考慮しているか
```

---

### プロンプト4: APIバージョニングの判断

```
あなたはシニアバックエンドエンジニアです。以下の変更が「破壊的変更」かどうか判定し、適切な対応を教えてください。

【変更内容】
1. 新しいフィールドを追加（`age`フィールド追加）
2. 既存フィールドを削除（`name`削除）
3. フィールド名を変更（`name` → `first_name`）
4. デフォルト値を変更（`status`のデフォルトを "active" → "pending"）
5. 配列を返すAPIを、ページネーション付きオブジェクトに変更
6. 必須フィールドを追加（POSTリクエストに`phone`が必須に）

【質問】
1. 「上記のそれぞれについて、破壊的変更か非破壊的変更か判定してください。」
2. 「破壊的変更の場合、どのように対応しますか？」
3. 「v1とv2を同時に維持する場合、いつまでv1をサポートしますか？」
4. 「廃止予定（Deprecation）をクライアントにどう通知しますか？」

私が回答した後、以下を確認してください：
- 破壊的変更の定義を理解しているか
- 後方互換性の重要性を理解しているか
- クライアントへの影響を考慮しているか
```

---

**これらのプロンプトをAIに貼り付けて、対話形式で学習してください。間違えても大丈夫です。シニアエンジニアは「失敗から学ぶ」ことを知っています。**
