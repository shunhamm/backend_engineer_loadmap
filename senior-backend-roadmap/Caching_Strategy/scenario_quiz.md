# Caching Strategy - ケーススタディ

## シナリオ1: Cache Stampede（Thundering Herd）によるDB過負荷

### 状況
人気記事のページで、定期的にDBがダウンする問題が発生しています。

**構成**
- Redis Cache（TTL: 1時間）
- PostgreSQL

**問題の発生タイミング**
- 毎時00分ちょうどにDBのCPUが100%になり、タイムアウトエラーが多発
- 記事ID=1（最も人気）のキャッシュが切れるタイミング

**コード**
```python
@app.get("/api/post/{post_id}")
def get_post(post_id: int):
    cache_key = f"post:{post_id}"
    post = redis.get(cache_key)

    if not post:
        # キャッシュミス: DBから取得
        post = db.query("SELECT * FROM posts WHERE id = ?", post_id)
        redis.set(cache_key, post, ex=3600)  # TTL 1時間

    return post
```

**アクセスログ（毎時00分）**
```
10:00:00.001 GET /api/post/1 → Cache Miss → DB Query
10:00:00.002 GET /api/post/1 → Cache Miss → DB Query
10:00:00.003 GET /api/post/1 → Cache Miss → DB Query
... (1000リクエストが同時にDB問い合わせ)
```

### 設問

1. **なぜ毎時00分にDB過負荷が発生するのか、Cache Stampede（Thundering Herd）のメカニズムを説明してください。**

2. **以下の対策をそれぞれ評価してください。**
   - Mutex Lock（最初の1リクエストだけDBアクセス）
   - TTLにランダム幅を持たせる（3600 ± 300秒）
   - Probabilistic Early Expiration
   - キャッシュを無限（TTL=0）に設定

3. **Mutex Lockを実装する場合の疑似コードを書いてください。デッドロックやロック取得失敗を考慮してください。**

---

## シナリオ2: キャッシュとDBの不整合

### 状況
ユーザープロフィール更新後も、古い情報が表示され続ける問題が報告されています。

**構成**
- Cache-Aside戦略
- TTL: 1時間

**問題の再現手順**
1. ユーザーがプロフィールを更新（名前: "Alice" → "Alice Smith"）
2. プロフィールページを表示 → "Alice"のまま
3. 1時間後に正しく "Alice Smith" に更新される

**コード**
```python
# プロフィール取得
@app.get("/api/user/{user_id}")
def get_user(user_id: int):
    cache_key = f"user:{user_id}"
    user = redis.get(cache_key)

    if not user:
        user = db.query("SELECT * FROM users WHERE id = ?", user_id)
        redis.set(cache_key, user, ex=3600)

    return user

# プロフィール更新
@app.put("/api/user/{user_id}")
def update_user(user_id: int, name: str):
    db.execute("UPDATE users SET name = ? WHERE id = ?", name, user_id)
    return {"message": "Updated"}
```

### 設問

1. **なぜプロフィール更新後も古いデータが表示されるのか、Cache-Aside戦略の問題点を説明してください。**

2. **以下の対策をそれぞれ評価してください。**
   - Write-Through（更新時にキャッシュも更新）
   - Cache Invalidation（更新時にキャッシュを削除）
   - TTLを短くする（1時間 → 5分）
   - Read-your-writes Consistency（更新後30秒はDBから読む）

3. **Cache Invalidationを実装する場合、削除タイミングはトランザクションのBefore/Afterどちらですか？理由も含めて答えてください。**

---

## シナリオ3: Redis Evictionによるセッション切れ

### 状況
アクセス増加時に、ログイン中のユーザーが突然ログアウトされる問題が多発しています。

**構成**
- Redis: maxmemory=2GB
- Eviction Policy: `allkeys-lru`
- セッションデータをRedisに保存

**調査結果**
```bash
# Redis INFO
used_memory: 2.1GB
maxmemory: 2GB
evicted_keys: 15000  # 15000個のキーが削除された
```

**セッションコード**
```python
# ログイン
@app.post("/api/login")
def login(username: str, password: str):
    # 認証処理
    session_id = generate_session_id()
    redis.set(f"session:{session_id}", user_data)  # TTLなし
    return {"session_id": session_id}

# セッション確認
@app.get("/api/me")
def get_current_user(session_id: str):
    user_data = redis.get(f"session:{session_id}")
    if not user_data:
        return {"error": "Not logged in"}
    return user_data
```

### 設問

1. **なぜセッションが削除されるのか、LRU Evictionの動作を説明してください。**

2. **以下の対策をそれぞれ評価してください。**
   - maxmemoryを4GBに増やす
   - Eviction Policyを`noeviction`に変更
   - Eviction Policyを`volatile-lru`に変更し、セッションにTTLを設定
   - セッションとキャッシュを別Redisインスタンスに分離

3. **セッションにTTLを設定する場合、適切なTTL値と延長戦略を提案してください。**

---

## シナリオ4: Cache Penetrationによる攻撃

### 状況
存在しないユーザーIDへの大量リクエストで、DBが過負荷になっています。

**アクセスログ**
```
10:00:00 GET /api/user/999999 → 404
10:00:01 GET /api/user/999998 → 404
10:00:02 GET /api/user/999997 → 404
... (1秒ごとに10000リクエスト)
```

**コード**
```python
@app.get("/api/user/{user_id}")
def get_user(user_id: int):
    cache_key = f"user:{user_id}"
    user = redis.get(cache_key)

    if not user:
        user = db.query("SELECT * FROM users WHERE id = ?", user_id)
        if user:
            redis.set(cache_key, user, ex=3600)
        return user or {"error": "Not found"}

    return user
```

**問題**:
- 存在しないユーザーは毎回DBアクセス
- キャッシュが効かない

### 設問

1. **なぜキャッシュが効かないのか、Cache Penetrationのメカニズムを説明してください。**

2. **以下の対策をそれぞれ評価してください。**
   - 存在しないIDもキャッシュ（値: null、TTL: 5分）
   - Bloom Filter（存在しないIDを事前フィルタ）
   - Rate Limiting（1IPあたり10req/s）
   - ユーザーIDの範囲チェック（1〜1000000のみ許可）

3. **Bloom Filterを使う場合のメリット・デメリットを説明し、実装の疑似コードを示してください。**

---

## シナリオ5: Redis AOF復旧の失敗

### 状況
Redisサーバーがクラッシュし、再起動後にAOFファイルが壊れているため復旧できません。

**エラーログ**
```
Bad file format reading the append only file: make a backup of your AOF file,
then use ./redis-check-aof --fix <filename>
```

**調査結果**
```bash
# AOFファイルサイズ
-rw-r--r-- 1 redis redis 50G appendonly.aof
```

AOFファイルが50GBと巨大。

**Redis設定**
```conf
appendonly yes
appendfsync everysec
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

### 設問

1. **なぜAOFファイルが50GBまで膨れ上がったのか、AOF Rewriteの仕組みを説明してください。**

2. **AOFファイルを修復するために、どのような手順を踏むべきですか？データロスのリスクも考慮してください。**

3. **今後AOFファイルが肥大化しないようにするため、以下の設定をそれぞれ評価してください。**
   - `auto-aof-rewrite-percentage`を50に変更
   - `auto-aof-rewrite-min-size`を1gbに変更
   - RDB + AOFの併用
   - AOFを無効化し、RDBのみ

---

## シナリオ6: キャッシュウォームアップの失敗

### 状況
サーバー再起動後、最初の数分間だけアクセスが極端に遅い問題が発生しています。

**問題**:
- 再起動直後はキャッシュが空
- すべてのリクエストがCache Miss → DB過負荷
- 数分後にキャッシュが溜まり、正常化

**現在のデプロイ手順**
```bash
1. アプリサーバーを再起動
2. ヘルスチェックが通ったらトラフィックを流す
```

### 設問

1. **再起動直後に遅い理由を、Cold Start問題として説明してください。**

2. **以下のキャッシュウォームアップ戦略をそれぞれ評価してください。**
   - 起動時に人気データを事前ロード
   - 段階的トラフィック増加（0% → 10% → 50% → 100%）
   - キャッシュの永続化（Redis RDB復元）
   - 常に一部のサーバーを稼働させたままローリング再起動

3. **「人気データを事前ロード」を実装する場合、どのデータをロードすべきですか？選定基準と具体例を示してください。**

---

## 解答のヒント

各シナリオの解答では、以下の観点を含めて記述してください。

1. **根本原因**: キャッシュ戦略、Eviction Policy、永続化の仕組み
2. **トレードオフ**: 各解決策のメリット・デメリット
3. **定量的な効果**: ヒット率、レスポンスタイム、メモリ使用量
4. **実務での判断基準**: どの状況でどの戦略を選ぶか

キャッシュは「速度」と「整合性」のトレードオフであり、完璧な解はありません。
