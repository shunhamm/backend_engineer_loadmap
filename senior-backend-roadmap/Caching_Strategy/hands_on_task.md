# Caching Strategy - 実践課題

## 課題1: Cache-Asideパターンを実装してヒット率を測定する

### 目的
Redisを使ったCache-Asideパターンを実装し、キャッシュヒット率を定量的に測定する。

### 環境構築

```bash
docker run -d --name redis -p 6379:6379 redis:latest
docker run -d --name postgres -e POSTGRES_PASSWORD=password -p 5432:5432 postgres:15
```

### タスク

#### Step 1: Cache-Aside実装

```python
# cache_aside.py
import redis
import psycopg2
import time
import random

# 接続
r = redis.Redis(host='localhost', port=6379, decode_responses=True)
conn = psycopg2.connect("host=localhost port=5432 user=postgres password=password")

# テーブル作成
cursor = conn.cursor()
cursor.execute("""
    CREATE TABLE IF NOT EXISTS products (
        id SERIAL PRIMARY KEY,
        name VARCHAR(100),
        price INT
    )
""")

# ダミーデータ
for i in range(1, 1001):
    cursor.execute("INSERT INTO products (name, price) VALUES (%s, %s)", (f"Product {i}", random.randint(100, 10000)))
conn.commit()

# Cache-Aside実装
def get_product(product_id):
    cache_key = f"product:{product_id}"

    # キャッシュ確認
    cached = r.get(cache_key)
    if cached:
        return {"source": "cache", "data": cached}

    # キャッシュミス: DBから取得
    cursor.execute("SELECT * FROM products WHERE id = %s", (product_id,))
    product = cursor.fetchone()

    if product:
        r.set(cache_key, f"{product[1]} - ${product[2]}", ex=300)  # TTL 5分
        return {"source": "db", "data": product}

    return None

# ベンチマーク
def benchmark(access_pattern):
    cache_hits = 0
    db_hits = 0

    for product_id in access_pattern:
        result = get_product(product_id)
        if result["source"] == "cache":
            cache_hits += 1
        else:
            db_hits += 1

    total = cache_hits + db_hits
    hit_rate = (cache_hits / total) * 100
    print(f"Cache Hits: {cache_hits}, DB Hits: {db_hits}, Hit Rate: {hit_rate:.2f}%")

# テストケース1: ランダムアクセス
print("Test 1: Random Access")
r.flushall()
random_access = [random.randint(1, 1000) for _ in range(1000)]
benchmark(random_access)

# テストケース2: 人気商品（Zipf分布）
print("\nTest 2: Popular Products (Zipf)")
r.flushall()
popular_access = [random.choices(range(1, 101), weights=[1/(i**1.5) for i in range(1, 101)])[0] for _ in range(1000)]
benchmark(popular_access)

# テストケース3: 時系列アクセス（最新商品）
print("\nTest 3: Recent Products")
r.flushall()
recent_access = [random.randint(900, 1000) for _ in range(1000)]
benchmark(recent_access)
```

#### Step 2: 実行と結果分析

```bash
pip install redis psycopg2-binary
python cache_aside.py
```

**期待される結果**:
```
Test 1: Random Access
Cache Hits: 100, DB Hits: 900, Hit Rate: 10.00%

Test 2: Popular Products (Zipf)
Cache Hits: 850, DB Hits: 150, Hit Rate: 85.00%

Test 3: Recent Products
Cache Hits: 920, DB Hits: 80, Hit Rate: 92.00%
```

### 実験レポート

```markdown
## Cache-Aside実験レポート

### 実験結果
| アクセスパターン | Cache Hits | DB Hits | Hit Rate |
|--------------|-----------|---------|----------|
| Random | | | % |
| Popular (Zipf) | | | % |
| Recent | | | % |

### 考察
- なぜアクセスパターンでヒット率が変わるか:
- 実務での推奨TTL:
```

---

## 課題2: Cache Stampedeを再現して対策する

### 目的
Thundering Herdが発生する条件を再現し、Mutex Lockで解決する。

### タスク

#### Step 1: Cache Stampede再現

```python
# cache_stampede.py
import redis
import psycopg2
import time
from concurrent.futures import ThreadPoolExecutor

r = redis.Redis(host='localhost', port=6379, decode_responses=True)
conn = psycopg2.connect("host=localhost port=5432 user=postgres password=password")

db_access_count = 0

def get_product_no_lock(product_id):
    global db_access_count
    cache_key = f"product:{product_id}"

    cached = r.get(cache_key)
    if cached:
        return cached

    # キャッシュミス: DBアクセス
    db_access_count += 1
    time.sleep(0.5)  # DBクエリをシミュレート（重いクエリ）
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM products WHERE id = %s", (product_id,))
    product = cursor.fetchone()

    if product:
        r.set(cache_key, f"{product[1]} - ${product[2]}", ex=5)  # TTL 5秒
        return product

# Test: 100リクエストを同時実行
print("Test: Cache Stampede (No Lock)")
r.delete("product:1")  # キャッシュクリア
db_access_count = 0

with ThreadPoolExecutor(max_workers=100) as executor:
    futures = [executor.submit(get_product_no_lock, 1) for _ in range(100)]
    for f in futures:
        f.result()

print(f"DB Access Count: {db_access_count}")  # 期待: 100回（全リクエストがDB問い合わせ）
```

#### Step 2: Mutex Lockで解決

```python
def get_product_with_lock(product_id):
    global db_access_count
    cache_key = f"product:{product_id}"
    lock_key = f"lock:{cache_key}"

    cached = r.get(cache_key)
    if cached:
        return cached

    # ロック取得（NX: 存在しない場合のみセット、EX: TTL 10秒）
    if r.set(lock_key, "1", nx=True, ex=10):
        try:
            # DBアクセス
            db_access_count += 1
            time.sleep(0.5)
            cursor = conn.cursor()
            cursor.execute("SELECT * FROM products WHERE id = %s", (product_id,))
            product = cursor.fetchone()

            if product:
                r.set(cache_key, f"{product[1]} - ${product[2]}", ex=5)
                return product
        finally:
            r.delete(lock_key)
    else:
        # 他のプロセスがロック中 → 待機して再取得
        time.sleep(0.1)
        return get_product_with_lock(product_id)

# Test
print("\nTest: With Mutex Lock")
r.delete("product:1")
db_access_count = 0

with ThreadPoolExecutor(max_workers=100) as executor:
    futures = [executor.submit(get_product_with_lock, 1) for _ in range(100)]
    for f in futures:
        f.result()

print(f"DB Access Count: {db_access_count}")  # 期待: 1回
```

### 実験レポート

```markdown
## Cache Stampede実験レポート

### 実験1: ロックなし
- DB Access Count:
- 実行時間:

### 実験2: Mutex Lock
- DB Access Count:
- 実行時間:

### 考察
- Mutex Lockの効果:
- デメリット（待機時間）:
```

---

## 課題3: LRU Evictionの動作を観察する

### 目的
RedisのLRU Eviction Policyがどのように動作するかを体験する。

### タスク

#### Step 1: LRU設定

```bash
# Redisに接続
redis-cli

# メモリ上限を10MBに設定
CONFIG SET maxmemory 10mb
CONFIG SET maxmemory-policy allkeys-lru
```

#### Step 2: データ投入とEviction観察

```python
# lru_eviction.py
import redis

r = redis.Redis(host='localhost', port=6379)

# 1MBのデータを15個投入（合計15MB > 10MB上限）
for i in range(15):
    key = f"data:{i}"
    value = "x" * (1024 * 1024)  # 1MB
    r.set(key, value)
    print(f"Set {key}")

# どのキーが削除されたか確認
print("\nRemaining keys:")
for i in range(15):
    key = f"data:{i}"
    if r.exists(key):
        print(f"{key} exists")
    else:
        print(f"{key} evicted")

# 統計確認
info = r.info("stats")
print(f"\nEvicted Keys: {info['evicted_keys']}")
```

#### Step 3: アクセス頻度の影響

```python
# 特定のキーだけ頻繁にアクセス
r.flushall()

# データ投入
for i in range(15):
    r.set(f"data:{i}", "x" * (1024 * 1024))

# data:0だけ頻繁にアクセス
for _ in range(100):
    r.get("data:0")

# さらにデータ追加
for i in range(15, 20):
    r.set(f"data:{i}", "x" * (1024 * 1024))

# data:0は残っているか？
if r.exists("data:0"):
    print("data:0 is still in cache (LRU worked!)")
else:
    print("data:0 was evicted")
```

### 実験レポート

```markdown
## LRU Eviction実験レポート

### 実験1: 単純な上限超過
- Evicted Keys:
- 削除されたキー:

### 実験2: アクセス頻度の影響
- data:0の状態:
- 考察:

### 実務への示唆
- LRUが有効なシーン:
- Eviction Policyの選び方:
```

---

## 課題4: Redis永続化（RDB + AOF）を設定する

### 目的
RedisのRDBとAOFを設定し、クラッシュ後のデータ復旧を体験する。

### タスク

#### Step 1: 永続化設定

```bash
# redis.confを編集
docker exec -it redis sh

# RDB設定
echo "save 60 1" >> /etc/redis/redis.conf      # 60秒以内に1回の書き込み
echo "save 300 10" >> /etc/redis/redis.conf    # 300秒以内に10回
echo "save 900 100" >> /etc/redis/redis.conf   # 900秒以内に100回

# AOF設定
echo "appendonly yes" >> /etc/redis/redis.conf
echo "appendfsync everysec" >> /etc/redis/redis.conf

# 再起動
docker restart redis
```

#### Step 2: データ投入とクラッシュシミュレーション

```python
# persistence_test.py
import redis
import time

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# データ投入
for i in range(100):
    r.set(f"key:{i}", f"value:{i}")

print("100 keys inserted")

# 60秒待機（RDB保存を待つ）
time.sleep(65)

# さらにデータ投入（AOFのみに記録）
for i in range(100, 150):
    r.set(f"key:{i}", f"value:{i}")

print("50 more keys inserted (AOF only)")
```

**Redisを強制終了**
```bash
docker kill redis
docker start redis
```

**復旧確認**
```python
# データが復旧しているか確認
r = redis.Redis(host='localhost', port=6379, decode_responses=True)

count_100 = sum(1 for i in range(100) if r.exists(f"key:{i}"))
count_150 = sum(1 for i in range(150) if r.exists(f"key:{i}"))

print(f"Keys 0-99 restored: {count_100}/100")
print(f"Keys 0-149 restored: {count_150}/150")
```

### 実験レポート

```markdown
## Redis永続化実験レポート

### 実験結果
- RDBで復旧したキー:
- AOFで復旧したキー:
- 合計復旧率:

### 考察
- RDB vs AOFのトレードオフ:
- 推奨設定:
```

---

## 成果物

各課題で以下のファイルを作成してください。

```
hands_on_results/
├── task1_cache_aside_report.md
├── task2_cache_stampede_report.md
├── task3_lru_eviction_report.md
└── task4_redis_persistence_report.md
```

**評価ポイント**
- 定量的なデータ（ヒット率、DB Access Count、Evicted Keys）
- キャッシュ戦略のトレードオフを理解している
- 実務での判断基準を示せている
