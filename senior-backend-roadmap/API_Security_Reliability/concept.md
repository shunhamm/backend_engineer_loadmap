# API Security & Reliability

## なぜ重要か
APIの設計ミスは、セキュリティ脆弱性とシステム障害の最大の原因。冪等性の理解不足で重複課金、Rate Limitingなしで DoS攻撃、JWT の誤用で認証突破など、本番で致命的な問題を引き起こす。

---

## 1. Idempotency（冪等性）

### なぜ重要か
ネットワークの不安定性により、クライアントは同じリクエストを複数回送信する可能性がある。冪等性がないと、2重課金、在庫の過剰減算などが発生する。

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

### 冪等性の実装

#### 1. Idempotency Key（冪等キー）

```python
@app.post("/api/payment")
def create_payment(idempotency_key: str, amount: int):
    # キー存在確認
    existing = redis.get(f"idempotency:{idempotency_key}")
    if existing:
        return {"status": "already_processed", "transaction_id": existing}

    # 決済処理
    transaction_id = process_payment(amount)

    # キーを保存（24時間）
    redis.set(f"idempotency:{idempotency_key}", transaction_id, ex=86400)

    return {"status": "success", "transaction_id": transaction_id}
```

**使用例（クライアント）**:
```python
import uuid

# 一意なIDを生成
idempotency_key = str(uuid.uuid4())

# リトライしても同じキーを使用
for attempt in range(3):
    response = requests.post("/api/payment", json={
        "idempotency_key": idempotency_key,
        "amount": 10000
    })
    if response.status_code == 200:
        break
```

#### 2. Natural Idempotency（自然な冪等性）

```sql
-- PUTの例: 冪等
UPDATE users SET email = 'new@example.com' WHERE id = 123;
-- 何度実行しても同じ結果

-- POSTの例: 非冪等
INSERT INTO orders (user_id, amount) VALUES (123, 10000);
-- 実行するたびに新しいレコード

-- 冪等にする方法: UPSERT
INSERT INTO orders (id, user_id, amount) VALUES (456, 123, 10000)
ON CONFLICT (id) DO UPDATE SET amount = EXCLUDED.amount;
```

### トレードオフ

| 実装方法 | 実装コスト | 保証レベル | 適用シーン |
|---------|----------|----------|----------|
| Idempotency Key | 普通 | 高い | 決済、重要API |
| Natural Idempotency | 低い | 高い | PUT/DELETE |
| なし | 最低 | なし | 読み取り専用 |

### アンチパターン

❌ **POSTで同じリソースを更新**
```python
# 悪い例: 非冪等
@app.post("/api/user/{user_id}/increment-counter")
def increment_counter(user_id: int):
    db.execute("UPDATE users SET counter = counter + 1 WHERE id = ?", user_id)
    # リトライすると2回加算される
```

**対策**: PUTで絶対値を設定、またはIdempotency Key

---

## 2. Rate Limiting（レート制限）

### なぜ重要か
Rate Limitingなしでは、悪意のあるユーザーやBotが大量リクエストを送信し、サーバーをダウンさせる（DoS攻撃）。

### Rate Limitingアルゴリズム

#### Fixed Window（固定ウィンドウ）

**動作**:
- 1分ごとに100リクエストまで許可
- 1分経過でカウンターリセット

```python
def rate_limit_fixed_window(user_id):
    key = f"rate_limit:{user_id}:{int(time.time() / 60)}"
    count = redis.incr(key)
    redis.expire(key, 60)

    if count > 100:
        return False  # レート超過
    return True
```

**問題点**: ウィンドウ境界で2倍のリクエスト可能
```
9:00:59 → 100リクエスト
9:01:00 → 100リクエスト（カウンターリセット）
→ 2秒間で200リクエスト
```

#### Sliding Window（スライディングウィンドウ）

**動作**:
- 過去60秒間のリクエスト数をカウント

```python
def rate_limit_sliding_window(user_id):
    key = f"rate_limit:{user_id}"
    now = time.time()

    # 古いエントリを削除
    redis.zremrangebyscore(key, 0, now - 60)

    # 過去60秒のカウント
    count = redis.zcard(key)

    if count >= 100:
        return False

    # 新しいエントリ追加
    redis.zadd(key, {str(now): now})
    redis.expire(key, 60)

    return True
```

#### Token Bucket（トークンバケット）

**動作**:
- バケットに一定速度でトークンが補充される
- リクエストごとにトークンを1つ消費
- トークンがなければ拒否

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
        return False

    # トークン消費
    tokens -= 1
    redis.hset(key, mapping={'tokens': tokens, 'last_refill': now})
    redis.expire(key, 60)

    return True
```

### トレードオフ

| アルゴリズム | 精度 | 実装複雑度 | メモリ | 適用シーン |
|------------|------|----------|-------|----------|
| Fixed Window | 低い | 簡単 | 低い | プロトタイプ |
| Sliding Window | 高い | 普通 | 普通 | 一般的なAPI |
| Token Bucket | 最高 | 難しい | 低い | バースト対応 |

### レスポンスヘッダー

```
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1640000000
Retry-After: 60
```

### アンチパターン

❌ **Rate Limitingなし**
- DoS攻撃に脆弱

❌ **すべてのユーザーで共有のレート制限**
```python
# 悪い例: 全ユーザーで合計100 req/min
if redis.incr("rate_limit:global") > 100:
    return 429
# 1人の悪意あるユーザーが全体を止める
```

**対策**: ユーザーごとのレート制限

---

## 3. JWT vs Session

### Session-based Authentication

**動作**:
1. ログイン → サーバーがセッションIDを生成
2. セッションIDをCookieで保存
3. リクエストごとにセッションIDを送信
4. サーバーがRedisでセッションを検証

**メリット**:
- セッションを即座に無効化できる
- サーバー側で完全制御

**デメリット**:
- ステートフル（スケールアウト時にRedis必要）
- Redisがボトルネック

### JWT（JSON Web Token）

**動作**:
1. ログイン → サーバーがJWTを生成（署名付き）
2. JWTをクライアントに返す
3. リクエストごとにJWTを送信
4. サーバーが署名を検証（DB/Redisアクセス不要）

**JWT構造**:
```
header.payload.signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJ1c2VyX2lkIjoxMjMsImV4cCI6MTY0MDAwMDAwMH0.
7Hd8f9h3k2j1d9s8a7g6h5j4k3l2m1n0
```

**Payload例**:
```json
{
  "user_id": 123,
  "email": "user@example.com",
  "exp": 1640000000,  // 有効期限
  "iat": 1639990000   // 発行時刻
}
```

### トレードオフ

| 方式 | ステート | スケーラビリティ | 無効化 | 適用シーン |
|------|---------|--------------|-------|----------|
| Session | ステートフル | 普通（Redis必要） | 即座 | モノリス |
| JWT | ステートレス | 高い | 困難 | マイクロサービス |

### JWTのアンチパターン

❌ **機密情報をPayloadに含める**
```json
// 悪い例: JWTはBase64エンコードのみ（暗号化ではない）
{
  "user_id": 123,
  "credit_card": "1234-5678-9012-3456"  // デコードすれば見える
}
```

❌ **有効期限が長すぎる**
```python
# 悪い例: 1年間有効
token = jwt.encode({"user_id": 123, "exp": time.time() + 365*86400}, secret)
# トークンが漏洩しても1年間無効化できない
```

**対策**: Access Token（短期）+ Refresh Token（長期）

```python
# Access Token: 15分
access_token = jwt.encode({"user_id": 123, "exp": time.time() + 900}, secret)

# Refresh Token: 7日（Redisで管理）
refresh_token = str(uuid.uuid4())
redis.set(f"refresh:{refresh_token}", user_id, ex=7*86400)
```

---

## 4. APIバージョニング

### なぜ重要か
APIの破壊的変更は、既存クライアントを壊す。適切なバージョニング戦略が必要。

### バージョニング方式

#### URL Path（最も一般的）
```
GET /v1/users
GET /v2/users
```

**メリット**: 明示的、キャッシュしやすい
**デメリット**: URLが冗長

#### Query Parameter
```
GET /users?version=1
GET /users?version=2
```

**メリット**: 柔軟
**デメリット**: キャッシュが効きにくい

#### Header
```
GET /users
Accept: application/vnd.myapi.v1+json

GET /users
Accept: application/vnd.myapi.v2+json
```

**メリット**: URLが綺麗
**デメリット**: デバッグしにくい

### トレードオフ

| 方式 | 明示性 | キャッシュ | デバッグ | 推奨 |
|------|-------|----------|---------|------|
| URL Path | 高い | 容易 | 容易 | ○ |
| Query Parameter | 普通 | 困難 | 普通 | △ |
| Header | 低い | 困難 | 困難 | × |

---

## まとめ: 判断のポイント

1. **重要APIは必ず冪等性を実装**
   - 決済、在庫減算、ポイント付与

2. **Rate Limitingは必須**
   - Sliding WindowまたはToken Bucket
   - ユーザーごと + グローバル

3. **認証方式はアーキテクチャ次第**
   - モノリス → Session
   - マイクロサービス → JWT

4. **JWTの有効期限は短く**
   - Access Token: 15分
   - Refresh Token: 7日

5. **APIバージョニングはURL Pathで**
   - /v1/users, /v2/users
