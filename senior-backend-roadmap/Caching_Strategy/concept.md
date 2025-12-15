# Caching Strategy

## なぜ重要か
キャッシュは最も費用対効果の高いパフォーマンス改善手法。適切なキャッシュ戦略で、DBアクセスを90%削減できる。しかし、誤ったキャッシュ戦略は「古いデータが表示される」「キャッシュ爆発」「Thundering Herd」など深刻な問題を引き起こす。

---

## 1. キャッシュの階層

### キャッシュレイヤー

```
[Browser Cache] (数MB)
    ↓
[CDN Cache] (数GB〜TB)
    ↓
[Application Cache] (数GB) ← Redis, Memcached
    ↓
[Database Query Cache] (数GB)
    ↓
[Database Buffer Pool] (数GB〜数十GB)
    ↓
[Disk]
```

### 各レイヤーの特性

| レイヤー | ヒット時間 | 容量 | 適用データ | 制御 |
|---------|----------|------|-----------|------|
| Browser Cache | 0ms | 数MB | 静的ファイル | Cache-Control |
| CDN Cache | 10ms | TB単位 | 画像、JS、CSS | TTL, Purge |
| Redis | 1ms | GB単位 | ユーザーセッション、API | アプリ制御 |
| DB Query Cache | 0.1ms | GB単位 | SELECT結果 | DB自動 |

---

## 2. キャッシュ戦略パターン

### Cache-Aside（Lazy Loading）

**動作**:
1. アプリがキャッシュを確認
2. ヒットしたらキャッシュから返す
3. ミスしたらDBから取得し、キャッシュに保存

```python
def get_user(user_id):
    # キャッシュ確認
    user = redis.get(f"user:{user_id}")
    if user:
        return user  # キャッシュヒット

    # キャッシュミス: DBから取得
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    redis.set(f"user:{user_id}", user, ex=3600)  # TTL 1時間
    return user
```

**メリット**:
- 実装が簡単
- 使われるデータだけキャッシュされる

**デメリット**:
- 初回アクセスが遅い（Cache Miss Penalty）
- キャッシュとDBが不整合になる可能性

### Write-Through

**動作**:
1. アプリがDBに書き込む
2. 同時にキャッシュにも書き込む

```python
def update_user(user_id, name):
    # DB更新
    db.execute("UPDATE users SET name = ? WHERE id = ?", name, user_id)

    # キャッシュ更新
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    redis.set(f"user:{user_id}", user, ex=3600)
```

**メリット**:
- キャッシュが常に最新
- Read性能が安定

**デメリット**:
- Write性能が低下
- 読まれないデータもキャッシュされる

### Write-Behind（Write-Back）

**動作**:
1. アプリがキャッシュに書き込む
2. 非同期でDBに書き込む（バッチ）

**メリット**:
- Write性能が最速
- 書き込みをバッファリングできる

**デメリット**:
- データロスのリスク（キャッシュクラッシュ）
- 複雑な実装

### Refresh-Ahead

**動作**:
- TTL切れ前に自動でキャッシュを更新

**メリット**:
- Cache Miss Penaltyがない

**デメリット**:
- 読まれないデータも更新される
- 実装が複雑

### トレードオフ

| 戦略 | Read性能 | Write性能 | 整合性 | 実装難易度 | 適用シーン |
|------|---------|----------|-------|-----------|----------|
| Cache-Aside | 良い | 良い | 弱い | 簡単 | 一般的なWebアプリ |
| Write-Through | 最良 | 普通 | 強い | 普通 | リアルタイム性重視 |
| Write-Behind | 最良 | 最良 | 弱い | 難しい | 高スループット |
| Refresh-Ahead | 最良 | - | 普通 | 難しい | 頻繁アクセス |

---

## 3. Eviction Policies（削除ポリシー）

### なぜ重要か
キャッシュの容量は有限。どのデータを削除するかで、ヒット率が大きく変わる。

### 主要なEvictionポリシー

#### LRU（Least Recently Used）
- 最も長く使われていないデータを削除
- **最も一般的**

**動作**:
```
Cache: [A, B, C, D, E]  (容量5)
アクセス: F
→ A（最も長く使われていない）を削除
Cache: [B, C, D, E, F]
```

#### LFU（Least Frequently Used）
- 最も使用頻度が低いデータを削除

#### FIFO（First In First Out）
- 最も古いデータを削除

#### Random
- ランダムに削除

### トレードオフ

| ポリシー | ヒット率 | 実装複雑度 | メモリ | 適用シーン |
|---------|---------|----------|-------|----------|
| LRU | 高い | 普通 | 普通 | 一般的なアプリ |
| LFU | 最高 | 高い | 高い | アクセスパターンが固定 |
| FIFO | 低い | 簡単 | 低い | シンプルなケース |
| Random | 普通 | 簡単 | 低い | 実験・プロトタイプ |

### Redisの設定

```conf
# redis.conf
maxmemory 2gb
maxmemory-policy allkeys-lru  # LRU削除
```

**ポリシーオプション**:
- `allkeys-lru`: すべてのキーでLRU
- `volatile-lru`: TTL付きキーのみLRU
- `allkeys-lfu`: LFU
- `noeviction`: 削除しない（メモリ不足でエラー）

---

## 4. Redisの永続化設定

### なぜ重要か
Redisはインメモリだが、再起動でデータが消える。永続化設定でデータロスを防ぐ。

### RDB（Redis Database）

**動作**:
- 定期的にメモリ全体のスナップショットをディスクに保存

**設定**:
```conf
save 900 1      # 900秒以内に1回以上の書き込みがあれば保存
save 300 10     # 300秒以内に10回以上
save 60 10000   # 60秒以内に10000回以上
```

**メリット**:
- バックアップが容易
- パフォーマンス影響が小さい

**デメリット**:
- 最新データがロスする（数分単位）
- スナップショット時にメモリ2倍必要（Fork）

### AOF（Append Only File）

**動作**:
- すべての書き込みコマンドをログに記録

**設定**:
```conf
appendonly yes
appendfsync everysec  # 1秒ごとにディスクに書き込み
```

**fsyncオプション**:
- `always`: 毎回書き込み（最も安全、最も遅い）
- `everysec`: 1秒ごと（バランス型）
- `no`: OSに任せる（最速、データロスリスク）

**メリット**:
- データロスが最小（1秒以内）
- 復旧が確実

**デメリット**:
- ファイルサイズが大きい
- 復旧が遅い

### トレードオフ

| 方式 | データロス | パフォーマンス | ファイルサイズ | 推奨シーン |
|------|----------|-----------|------------|----------|
| RDB | 数分 | 高い | 小さい | セッションストア |
| AOF | 1秒 | 普通 | 大きい | 重要データ |
| RDB + AOF | 1秒 | 普通 | 大きい | 本番推奨 |

---

## 5. キャッシュの典型的な問題

### Cache Stampede（Thundering Herd）

**問題**:
- 人気のあるキャッシュが同時に期限切れ
- 大量のリクエストが同時にDBアクセス
- DBが過負荷でダウン

```python
# 悪い例
def get_popular_post():
    post = redis.get("post:1")
    if not post:
        # 1000リクエストが同時にDBアクセス
        post = db.query("SELECT * FROM posts WHERE id = 1")
        redis.set("post:1", post, ex=3600)
    return post
```

**対策1: Mutex Lock（Pessimistic Locking）**
```python
def get_popular_post():
    post = redis.get("post:1")
    if not post:
        # ロック取得
        if redis.set("lock:post:1", "1", nx=True, ex=10):
            post = db.query("SELECT * FROM posts WHERE id = 1")
            redis.set("post:1", post, ex=3600)
            redis.delete("lock:post:1")
        else:
            # 他のプロセスがロック中 → 待機して再取得
            time.sleep(0.1)
            return get_popular_post()
    return post
```

**対策2: Probabilistic Early Expiration**
```python
# TTL切れ前に確率的に更新
beta = 1.0
current_time = time.time()
delta = cached_time - current_time
if delta * beta * math.log(random.random()) < 0:
    # 更新
```

### Cache Penetration（キャッシュ貫通）

**問題**:
- 存在しないデータへのアクセス
- キャッシュにもDBにもない → 毎回DB問い合わせ

**対策**:
```python
# 空の結果もキャッシュ
user = db.query("SELECT * FROM users WHERE id = 999999")
if not user:
    redis.set("user:999999", "null", ex=300)  # 5分間キャッシュ
```

### Cache Avalanche（キャッシュ雪崩）

**問題**:
- 大量のキャッシュが同時に期限切れ

**対策**:
```python
# TTLにランダムな幅を持たせる
ttl = 3600 + random.randint(0, 300)  # 1時間 ± 5分
redis.set(f"user:{user_id}", user, ex=ttl)
```

### アンチパターン

❌ **すべてのデータをキャッシュ**
- 頻繁に更新されるデータ（在庫数、リアルタイムスコア）
- 対策: 更新頻度とアクセス頻度を考慮

❌ **TTLを無限に設定**
```python
redis.set("user:1", user)  # TTLなし → 古いデータが残る
```

❌ **キャッシュキーにユーザー入力を直接使用**
```python
# 悪い例: キーが無限に増える
keyword = request.args.get("q")
redis.set(f"search:{keyword}", results)  # キャッシュ爆発
```

---

## まとめ: 判断のポイント

1. **キャッシュ戦略はアクセスパターンで決める**
   - 読み取り多 → Cache-Aside
   - リアルタイム性 → Write-Through
   - 高スループット → Write-Behind

2. **TTLは更新頻度で決める**
   - 静的データ（ユーザープロフィール）: 1時間〜1日
   - 動的データ（タイムライン）: 1分〜5分
   - リアルタイム（在庫数）: キャッシュしない

3. **Eviction PolicyはLRUが無難**
   - アクセスパターンが不明ならLRU

4. **Redisの永続化は本番必須**
   - RDB + AOF（everysec）

5. **Cache Stampedeは必ず対策**
   - Mutex LockまたはProbabilistic Early Expiration

6. **存在しないデータもキャッシュ**
   - Cache Penetration対策
