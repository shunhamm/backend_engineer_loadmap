# Database Scaling - 実践課題

## 課題1: Master-Slave構成を構築してレプリケーション遅延を観察する

### 目的
PostgreSQLのReplicationを実際に構築し、レプリケーション遅延がアプリケーションに与える影響を体験する。

### 環境構築

**Docker ComposeでMaster-Slave構成**

```yaml
# docker-compose.yml
version: '3.8'
services:
  master:
    image: postgres:15
    environment:
      POSTGRES_USER: replicator
      POSTGRES_PASSWORD: password
      POSTGRES_DB: testdb
    ports:
      - "5432:5432"
    volumes:
      - ./master-init.sh:/docker-entrypoint-initdb.d/init.sh
    command: postgres -c wal_level=replica -c max_wal_senders=3

  slave:
    image: postgres:15
    environment:
      POSTGRES_USER: replicator
      POSTGRES_PASSWORD: password
    ports:
      - "5433:5432"
    depends_on:
      - master
    command: |
      bash -c "
      until pg_isready -h master -p 5432; do sleep 1; done
      pg_basebackup -h master -D /var/lib/postgresql/data -U replicator -v -P -R -X stream
      postgres
      "
```

```bash
# master-init.sh
#!/bin/bash
echo "host replication replicator 0.0.0.0/0 md5" >> /var/lib/postgresql/data/pg_hba.conf
```

```bash
docker-compose up -d
```

### タスク

#### Step 1: レプリケーション状態を確認

```sql
-- Masterに接続
psql -h localhost -p 5432 -U replicator -d testdb

-- レプリケーション状態確認
SELECT * FROM pg_stat_replication;

-- Slaveに接続
psql -h localhost -p 5433 -U replicator -d testdb

-- Slave状態確認
SELECT pg_is_in_recovery();  -- t（レプリケーション中）
```

#### Step 2: レプリケーション遅延を観察

**ターミナル1（Master）**
```sql
CREATE TABLE test_posts (id SERIAL PRIMARY KEY, content TEXT, created_at TIMESTAMP DEFAULT NOW());

-- 1秒ごとにデータ挿入
DO $$
BEGIN
  FOR i IN 1..100 LOOP
    INSERT INTO test_posts (content) VALUES ('Post ' || i);
    PERFORM pg_sleep(0.1);
  END LOOP;
END $$;
```

**ターミナル2（Slave）**
```sql
-- リアルタイムで件数確認
SELECT count(*) FROM test_posts;
-- 数秒遅れて増えていく様子を観察
```

**ターミナル3（レプリケーション遅延を計測）**
```sql
-- Masterで実行
SELECT EXTRACT(EPOCH FROM (NOW() - pg_last_xact_replay_timestamp())) AS replication_lag;
```

#### Step 3: レプリケーション遅延を意図的に発生させる

**重いクエリを実行してSlave側をブロック**
```sql
-- Slaveで実行（別セッション）
BEGIN;
SELECT * FROM test_posts FOR UPDATE;  -- ロック取得
-- COMMITせずに放置
```

**Masterで書き込み**
```sql
UPDATE test_posts SET content = 'Updated' WHERE id = 1;
```

**Slave側のレプリケーション遅延を確認**
```sql
SELECT EXTRACT(EPOCH FROM (NOW() - pg_last_xact_replay_timestamp())) AS replication_lag;
-- 数十秒〜数分の遅延が発生
```

### 実験レポート

```markdown
## Master-Slave Replication実験レポート

### 実験1: 通常のレプリケーション遅延
- Masterへの書き込み時刻:
- Slaveでの反映時刻:
- レプリケーション遅延:

### 実験2: Slave側のロックによる遅延
- ロック取得前の遅延:
- ロック取得後の遅延:
- 考察:

### 実務への示唆
- Read-after-Write Consistencyが必要なシーン:
- レプリケーション遅延の許容範囲:
```

---

## 課題2: Read Replicaによる負荷分散効果を測定する

### 目的
Read Replicaの台数を増やすことで、読み取りスループットがどれだけ向上するかを計測する。

### 環境構築

**Python負荷テストスクリプト**

```python
# load_test.py
import psycopg2
import time
from concurrent.futures import ThreadPoolExecutor, as_completed

def query_master():
    conn = psycopg2.connect("host=localhost port=5432 user=replicator password=password dbname=testdb")
    cursor = conn.cursor()
    start = time.time()
    cursor.execute("SELECT * FROM test_posts ORDER BY created_at DESC LIMIT 100")
    cursor.fetchall()
    elapsed = time.time() - start
    conn.close()
    return elapsed

def query_slave():
    conn = psycopg2.connect("host=localhost port=5433 user=replicator password=password dbname=testdb")
    cursor = conn.cursor()
    start = time.time()
    cursor.execute("SELECT * FROM test_posts ORDER BY created_at DESC LIMIT 100")
    cursor.fetchall()
    elapsed = time.time() - start
    conn.close()
    return elapsed

# Test 1: Masterのみ（100並行）
def test_master_only():
    with ThreadPoolExecutor(max_workers=100) as executor:
        futures = [executor.submit(query_master) for _ in range(100)]
        times = [f.result() for f in as_completed(futures)]
    print(f"Master only: Avg {sum(times)/len(times)*1000:.2f}ms, Max {max(times)*1000:.2f}ms")

# Test 2: Slaveに分散（100並行）
def test_with_slave():
    with ThreadPoolExecutor(max_workers=100) as executor:
        # 50リクエストずつ分散
        futures = [executor.submit(query_master) for _ in range(50)]
        futures += [executor.submit(query_slave) for _ in range(50)]
        times = [f.result() for f in as_completed(futures)]
    print(f"With Slave: Avg {sum(times)/len(times)*1000:.2f}ms, Max {max(times)*1000:.2f}ms")

if __name__ == "__main__":
    test_master_only()
    test_with_slave()
```

### タスク

#### Step 1: 負荷テスト実行

```bash
pip install psycopg2-binary
python load_test.py
```

**期待される結果**:
```
Master only: Avg 150ms, Max 300ms
With Slave: Avg 80ms, Max 150ms
```

#### Step 2: 接続数を確認

```sql
-- Masterの接続数
SELECT count(*) FROM pg_stat_activity WHERE datname = 'testdb';

-- Slaveの接続数
SELECT count(*) FROM pg_stat_activity WHERE datname = 'testdb';
```

### 実験レポート

```markdown
## Read Replica負荷分散実験レポート

### 実験結果
| 構成 | 平均レスポンス | 最大レスポンス | スループット |
|-----|------------|-----------|----------|
| Masterのみ | ms | ms | req/s |
| Master + Slave | ms | ms | req/s |

### 考察
- Read Replicaの効果:
- 台数を増やせば線形にスケールするか:
```

---

## 課題3: Hash-based Shardingを実装する

### 目的
アプリケーション層でShardingロジックを実装し、データが分散される様子を観察する。

### 環境構築

**4つのShardを作成**

```yaml
# docker-compose.yml
version: '3.8'
services:
  shard1:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: shard1
    ports:
      - "5432:5432"

  shard2:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: shard2
    ports:
      - "5433:5432"

  shard3:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: shard3
    ports:
      - "5434:5432"

  shard4:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: shard4
    ports:
      - "5435:5432"
```

### タスク

#### Step 1: Shardingロジックを実装

```python
# sharding.py
import psycopg2
import hashlib

SHARDS = [
    {"host": "localhost", "port": 5432, "dbname": "shard1"},
    {"host": "localhost", "port": 5433, "dbname": "shard2"},
    {"host": "localhost", "port": 5434, "dbname": "shard3"},
    {"host": "localhost", "port": 5435, "dbname": "shard4"},
]

def get_shard_id(user_id):
    return hash(user_id) % len(SHARDS)

def get_connection(user_id):
    shard_id = get_shard_id(user_id)
    shard = SHARDS[shard_id]
    return psycopg2.connect(
        host=shard["host"],
        port=shard["port"],
        dbname=shard["dbname"],
        user="user",
        password="password"
    )

# 各Shardにテーブル作成
for shard in SHARDS:
    conn = psycopg2.connect(**shard, user="user", password="password")
    cursor = conn.cursor()
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS users (
            user_id INT PRIMARY KEY,
            name VARCHAR(100),
            email VARCHAR(255)
        )
    """)
    conn.commit()
    conn.close()

# ユーザー登録
def create_user(user_id, name, email):
    conn = get_connection(user_id)
    cursor = conn.cursor()
    cursor.execute("INSERT INTO users (user_id, name, email) VALUES (%s, %s, %s)", (user_id, name, email))
    conn.commit()
    conn.close()
    print(f"User {user_id} created in Shard {get_shard_id(user_id)}")

# ユーザー取得
def get_user(user_id):
    conn = get_connection(user_id)
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE user_id = %s", (user_id,))
    result = cursor.fetchone()
    conn.close()
    return result

# テスト
if __name__ == "__main__":
    # 100ユーザー作成
    for i in range(1, 101):
        create_user(i, f"User {i}", f"user{i}@example.com")

    # 各Shardのデータ件数を確認
    for idx, shard in enumerate(SHARDS):
        conn = psycopg2.connect(**shard, user="user", password="password")
        cursor = conn.cursor()
        cursor.execute("SELECT count(*) FROM users")
        count = cursor.fetchone()[0]
        print(f"Shard {idx}: {count} users")
        conn.close()
```

#### Step 2: データ分散を確認

```bash
python sharding.py
```

**期待される結果**:
```
Shard 0: 25 users
Shard 1: 25 users
Shard 2: 25 users
Shard 3: 25 users
```

#### Step 3: Cross-Shard Queryを実装

```python
# 全ユーザーの検索（Cross-Shard Query）
def search_users_by_name(name_pattern):
    results = []
    for shard in SHARDS:
        conn = psycopg2.connect(**shard, user="user", password="password")
        cursor = conn.cursor()
        cursor.execute("SELECT * FROM users WHERE name LIKE %s", (f"%{name_pattern}%",))
        results.extend(cursor.fetchall())
        conn.close()
    return results

# テスト
users = search_users_by_name("User 1")
print(f"Found {len(users)} users")
```

### 実験レポート

```markdown
## Sharding実験レポート

### 実験1: データ分散
| Shard | ユーザー数 | 割合 |
|-------|----------|-----|
| Shard 0 | 人 | % |
| Shard 1 | 人 | % |
| Shard 2 | 人 | % |
| Shard 3 | 人 | % |

### 実験2: Cross-Shard Query
- クエリ実行時間:
- アクセスしたShard数:
- 考察:

### 実務への示唆
- Sharding Keyの選び方:
- Cross-Shard Queryの回避策:
```

---

## 課題4: Eventual Consistencyを体感する

### 目的
DynamoDB（AP）のEventual Consistencyがどのように動作するかを体験する。

### 環境構築

**LocalStackでDynamoDBをローカル起動**

```bash
docker run -d --name localstack -p 4566:4566 localstack/localstack
```

**Pythonスクリプト**

```python
# eventual_consistency.py
import boto3
import time
from concurrent.futures import ThreadPoolExecutor

# LocalStackのDynamoDB
dynamodb = boto3.client('dynamodb', endpoint_url='http://localhost:4566', region_name='us-east-1')

# テーブル作成
dynamodb.create_table(
    TableName='counters',
    KeySchema=[{'AttributeName': 'id', 'KeyType': 'HASH'}],
    AttributeDefinitions=[{'AttributeName': 'id', 'AttributeType': 'S'}],
    BillingMode='PAY_PER_REQUEST'
)

# 初期値
dynamodb.put_item(TableName='counters', Item={'id': {'S': 'counter1'}, 'value': {'N': '0'}})

def increment_counter():
    # カウンターを読み取り
    response = dynamodb.get_item(TableName='counters', Key={'id': {'S': 'counter1'}})
    value = int(response['Item']['value']['N'])

    # インクリメント
    dynamodb.put_item(TableName='counters', Item={'id': {'S': 'counter1'}, 'value': {'N': str(value + 1)}})

# 10スレッドで同時にインクリメント
with ThreadPoolExecutor(max_workers=10) as executor:
    futures = [executor.submit(increment_counter) for _ in range(10)]
    for f in futures:
        f.result()

# 結果確認
response = dynamodb.get_item(TableName='counters', Key={'id': {'S': 'counter1'}})
print(f"Expected: 10, Actual: {response['Item']['value']['N']}")
```

### タスク

#### Step 1: Eventual Consistencyでカウンターが壊れる

```bash
pip install boto3
python eventual_consistency.py
```

**期待される結果**:
```
Expected: 10, Actual: 3
```

#### Step 2: Strong Consistencyで修正（ただしAtomicではない）

```python
# Strong Consistencyで読み取り
response = dynamodb.get_item(
    TableName='counters',
    Key={'id': {'S': 'counter1'}},
    ConsistentRead=True  # Strong Consistency
)
```

**結果**: それでも壊れる（Read-Modify-Writeが原子的でないため）

#### Step 3: Atomic操作で解決

```python
# UpdateItemでAtomic操作
dynamodb.update_item(
    TableName='counters',
    Key={'id': {'S': 'counter1'}},
    UpdateExpression='SET #v = #v + :inc',
    ExpressionAttributeNames={'#v': 'value'},
    ExpressionAttributeValues={':inc': {'N': '1'}}
)
```

### 実験レポート

```markdown
## Eventual Consistency実験レポート

### 実験1: Eventual Consistency
- 期待値: 10
- 実際の値:
- 考察:

### 実験2: Strong Consistency
- 期待値: 10
- 実際の値:
- 考察:

### 実験3: Atomic操作
- 期待値: 10
- 実際の値:
- 考察:

### 実務への示唆
- Eventual Consistencyが許容できるシーン:
- Strong Consistencyが必須のシーン:
```

---

## 成果物

各課題で以下のファイルを作成してください。

```
hands_on_results/
├── task1_replication_lag_report.md
├── task2_read_replica_report.md
├── task3_sharding_report.md
└── task4_eventual_consistency_report.md
```

**評価ポイント**
- 定量的なデータ（遅延時間、スループット、データ分布）
- アーキテクチャのトレードオフを理解している
- 実務での判断基準を示せている
