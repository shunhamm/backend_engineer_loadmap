# RDBMS Internal - 実践課題

## 課題1: トランザクション分離レベルの挙動を観察する

### 目的
Read Committed、Repeatable Read、Serializableの違いを実際に体験する。

### 環境構築

**1. Docker ComposeでPostgreSQLを起動**

```yaml
# docker-compose.yml
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: testdb
    ports:
      - "5432:5432"
```

```bash
docker-compose up -d
```

**2. テーブル作成**

```bash
docker exec -it <container_id> psql -U user -d testdb

CREATE TABLE accounts (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    balance INT
);

INSERT INTO accounts (name, balance) VALUES ('Alice', 1000), ('Bob', 500);
```

### タスク

#### Step 1: Dirty Readの確認（Read Uncommitted相当）

PostgreSQLはRead Uncommittedをサポートしていないため、代わりにRead Committedでの挙動を確認します。

**ターミナル1（Transaction A）**
```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;
UPDATE accounts SET balance = 900 WHERE name = 'Alice';
-- まだコミットしない
```

**ターミナル2（Transaction B）**
```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM accounts WHERE name = 'Alice';
-- 結果は？
```

**観察ポイント**:
- Transaction Bは1000（更新前）を返す
- Read Committedは未コミットデータを読まない

**ターミナル1でコミット**
```sql
COMMIT;
```

**ターミナル2で再度SELECT**
```sql
SELECT balance FROM accounts WHERE name = 'Alice';
-- 結果は？
```

#### Step 2: Non-repeatable Readの確認

**ターミナル1（Transaction A）**
```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM accounts WHERE name = 'Alice';
-- 結果: 900

-- ここで待機（まだコミットしない）
```

**ターミナル2（Transaction B）**
```sql
BEGIN;
UPDATE accounts SET balance = 800 WHERE name = 'Alice';
COMMIT;
```

**ターミナル1で再度SELECT**
```sql
SELECT balance FROM accounts WHERE name = 'Alice';
-- 結果: 800（変わった！）

COMMIT;
```

#### Step 3: Repeatable Readで防ぐ

**ターミナル1（Transaction A）**
```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE name = 'Alice';
-- 結果: 800
```

**ターミナル2（Transaction B）**
```sql
BEGIN;
UPDATE accounts SET balance = 700 WHERE name = 'Alice';
COMMIT;
```

**ターミナル1で再度SELECT**
```sql
SELECT balance FROM accounts WHERE name = 'Alice';
-- 結果: 800（変わらない！）

COMMIT;
```

### 実験レポート

```markdown
## トランザクション分離レベル実験レポート

### 実験1: Read Committed
| タイミング | Transaction A | Transaction B | Aliceの残高 |
|----------|--------------|--------------|-----------|
| 初期値 | - | - | 1000 |
| A: UPDATE | 900 (未コミット) | - | ? |
| B: SELECT | - | SELECT実行 | ? |
| A: COMMIT | COMMIT | - | ? |
| B: SELECT | - | SELECT実行 | ? |

### 実験2: Repeatable Read
| タイミング | Transaction A | Transaction B | Aliceの残高 |
|----------|--------------|--------------|-----------|
| A: SELECT | 800 | - | 800 |
| B: UPDATE & COMMIT | - | 700にCOMMIT | ? |
| A: SELECT | SELECT実行 | - | ? |

### 考察
- Read CommittedとRepeatable Readの違い:
- 実務でどちらを使うべきか:
```

---

## 課題2: インデックスの効果を計測する

### 目的
インデックスの有無で、クエリ速度がどれだけ変わるかを体験する。

### 環境構築

**1. 大量データを生成**

```sql
-- 100万件のダミーデータを生成
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255),
    age INT,
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

-- データ生成（数分かかる）
INSERT INTO users (email, age, country)
SELECT
    'user' || i || '@example.com',
    (RANDOM() * 80 + 18)::INT,
    CASE (RANDOM() * 3)::INT
        WHEN 0 THEN 'Japan'
        WHEN 1 THEN 'USA'
        ELSE 'UK'
    END
FROM generate_series(1, 1000000) AS i;
```

### タスク

#### Step 1: インデックスなしのクエリ速度

```sql
-- クエリ1: 等価検索
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'user50000@example.com';

-- クエリ2: 範囲検索
EXPLAIN ANALYZE SELECT * FROM users WHERE age BETWEEN 25 AND 35;

-- クエリ3: ソート
EXPLAIN ANALYZE SELECT * FROM users ORDER BY created_at DESC LIMIT 100;
```

**結果を記録**:
```
クエリ1: ms (Seq Scan)
クエリ2: ms (Seq Scan)
クエリ3: ms (Seq Scan)
```

#### Step 2: インデックス作成

```sql
CREATE INDEX idx_email ON users (email);
CREATE INDEX idx_age ON users (age);
CREATE INDEX idx_created_at ON users (created_at);
```

#### Step 3: インデックスありのクエリ速度

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'user50000@example.com';
EXPLAIN ANALYZE SELECT * FROM users WHERE age BETWEEN 25 AND 35;
EXPLAIN ANALYZE SELECT * FROM users ORDER BY created_at DESC LIMIT 100;
```

**結果を記録**:
```
クエリ1: ms (Index Scan)
クエリ2: ms (Index Scan)
クエリ3: ms (Index Scan)
```

#### Step 4: 複合インデックスの実験

```sql
-- 複合インデックス作成
CREATE INDEX idx_country_age ON users (country, age);

-- テストクエリ
EXPLAIN ANALYZE SELECT * FROM users WHERE country = 'Japan';
EXPLAIN ANALYZE SELECT * FROM users WHERE country = 'Japan' AND age = 30;
EXPLAIN ANALYZE SELECT * FROM users WHERE age = 30;  -- インデックス使われない
EXPLAIN ANALYZE SELECT * FROM users WHERE country = 'Japan' AND age BETWEEN 25 AND 35;
```

### 実験レポート

```markdown
## インデックス実験レポート

### 実験1: インデックスなし
| クエリ | 実行時間 | Scan Type | Rows Scanned |
|-------|---------|-----------|--------------|
| email検索 | ms | Seq Scan | 行 |
| age範囲検索 | ms | Seq Scan | 行 |
| ソート | ms | Seq Scan | 行 |

### 実験2: インデックスあり
| クエリ | 実行時間 | Scan Type | Rows Scanned |
|-------|---------|-----------|--------------|
| email検索 | ms | Index Scan | 行 |
| age範囲検索 | ms | Index Scan | 行 |
| ソート | ms | Index Scan | 行 |

### 実験3: 複合インデックス
| クエリ | インデックス使用 | 実行時間 |
|-------|-------------|---------|
| country単独 | ○/× | ms |
| country + age | ○/× | ms |
| age単独 | ○/× | ms |

### 考察
- インデックスによる速度改善率:
- 複合インデックスの左端一致の法則:
- インデックスのトレードオフ:
```

---

## 課題3: 接続プール枯渇を再現する

### 目的
接続プールのサイズ設定が不適切だと、どのような問題が起こるかを体験する。

### 環境構築

**1. Pythonアプリを作成**

```python
# app.py
from flask import Flask, jsonify
from sqlalchemy import create_engine, text
import time

app = Flask(__name__)

# 接続プール設定（意図的に小さく）
DATABASE_URL = "postgresql://user:password@localhost:5432/testdb"
engine = create_engine(
    DATABASE_URL,
    pool_size=3,        # 最小3接続
    max_overflow=2,     # 最大5接続
    pool_timeout=5      # 5秒でタイムアウト
)

@app.route("/slow-query")
def slow_query():
    with engine.connect() as conn:
        # 10秒かかるクエリ
        conn.execute(text("SELECT pg_sleep(10)"))
        return jsonify({"message": "Done"})

@app.route("/fast-query")
def fast_query():
    with engine.connect() as conn:
        result = conn.execute(text("SELECT 1"))
        return jsonify({"message": "Fast"})

if __name__ == "__main__":
    app.run(port=5000)
```

**2. サーバー起動**
```bash
pip install flask sqlalchemy psycopg2-binary
python app.py
```

### タスク

#### Step 1: 接続プール枯渇を再現

```bash
# ターミナル1-6で同時実行
for i in {1..6}; do
    curl http://localhost:5000/slow-query &
done
```

**別ターミナルで**
```bash
# 7番目のリクエスト（fast-query）
time curl http://localhost:5000/fast-query
```

**観察ポイント**:
- 7番目のリクエストはタイムアウトエラーになる
- `TimeoutError: QueuePool limit of size 3 overflow 2 reached`

#### Step 2: PostgreSQL側で接続数を確認

```sql
-- 接続数確認
SELECT count(*), state FROM pg_stat_activity WHERE datname = 'testdb' GROUP BY state;

-- 詳細
SELECT pid, state, query_start, state_change, query
FROM pg_stat_activity
WHERE datname = 'testdb';
```

#### Step 3: 接続プールを増やす

```python
# pool_size=10, max_overflow=20に変更
engine = create_engine(
    DATABASE_URL,
    pool_size=10,
    max_overflow=20,
    pool_timeout=5
)
```

再度テストし、タイムアウトが発生しないことを確認。

### 実験レポート

```markdown
## 接続プール実験レポート

### 実験1: pool_size=3, max_overflow=2
- 6つのslow-queryを同時実行した結果:
- 7番目のfast-queryの結果:
- エラーメッセージ:

### 実験2: PostgreSQL側の接続数
- active状態の接続数:
- idle状態の接続数:

### 実験3: pool_size=10, max_overflow=20
- 6つのslow-queryを同時実行した結果:
- 7番目のfast-queryの結果:

### 考察
- 接続プールの適切なサイズ:
- タイムアウト設定の推奨値:
```

---

## 課題4: N+1問題を再現して解決する

### 目的
ORMのLazy LoadingによるN+1問題を体験し、Eager Loadingで解決する。

### 環境構築

**1. テーブル作成**

```sql
CREATE TABLE authors (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255),
    author_id INT REFERENCES authors(id)
);

-- ダミーデータ
INSERT INTO authors (name) SELECT 'Author ' || i FROM generate_series(1, 100) AS i;
INSERT INTO posts (title, author_id)
SELECT 'Post ' || i, ((i - 1) % 100) + 1
FROM generate_series(1, 10000) AS i;
```

**2. Pythonアプリ**

```python
# n_plus_one.py
from sqlalchemy import create_engine, Column, Integer, String, ForeignKey
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker, relationship, joinedload
import time

Base = declarative_base()

class Author(Base):
    __tablename__ = 'authors'
    id = Column(Integer, primary_key=True)
    name = Column(String)
    posts = relationship('Post', back_populates='author')

class Post(Base):
    __tablename__ = 'posts'
    id = Column(Integer, primary_key=True)
    title = Column(String)
    author_id = Column(Integer, ForeignKey('authors.id'))
    author = relationship('Author', back_populates='posts')

DATABASE_URL = "postgresql://user:password@localhost:5432/testdb"
engine = create_engine(DATABASE_URL, echo=True)  # echo=Trueで発行されるSQLを表示
Session = sessionmaker(bind=engine)

# Lazy Loading（N+1問題）
def test_lazy_loading():
    session = Session()
    start = time.time()

    posts = session.query(Post).limit(100).all()
    for post in posts:
        print(f"{post.title} by {post.author.name}")  # ← ここで毎回クエリ

    print(f"Lazy Loading: {time.time() - start:.2f}s")
    session.close()

# Eager Loading（joinedload）
def test_eager_loading_joined():
    session = Session()
    start = time.time()

    posts = session.query(Post).options(joinedload(Post.author)).limit(100).all()
    for post in posts:
        print(f"{post.title} by {post.author.name}")

    print(f"Eager Loading (joinedload): {time.time() - start:.2f}s")
    session.close()

# Eager Loading（selectinload）
def test_eager_loading_selectin():
    session = Session()
    start = time.time()

    posts = session.query(Post).options(selectinload(Post.author)).limit(100).all()
    for post in posts:
        print(f"{post.title} by {post.author.name}")

    print(f"Eager Loading (selectinload): {time.time() - start:.2f}s")
    session.close()

if __name__ == "__main__":
    print("\n=== Lazy Loading (N+1) ===")
    test_lazy_loading()

    print("\n=== Eager Loading (joinedload) ===")
    test_eager_loading_joined()

    print("\n=== Eager Loading (selectinload) ===")
    test_eager_loading_selectin()
```

### タスク

#### Step 1: N+1問題を観察

```bash
python n_plus_one.py
```

**出力を確認**:
- Lazy Loading: 101回のクエリ（1回のSELECT posts + 100回のSELECT authors）
- Eager Loading (joinedload): 1回のクエリ（JOIN）
- Eager Loading (selectinload): 2回のクエリ（1回のSELECT posts + 1回のSELECT authors IN (...)）

#### Step 2: 実行時間を比較

```markdown
| 方式 | クエリ数 | 実行時間 |
|-----|---------|---------|
| Lazy Loading | 101回 | s |
| joinedload | 1回 | s |
| selectinload | 2回 | s |
```

### 実験レポート

```markdown
## N+1問題実験レポート

### 実験結果
| 方式 | クエリ数 | 実行時間 | 発行されるSQL |
|-----|---------|---------|------------|
| Lazy Loading | 回 | s | SELECT * FROM posts; SELECT * FROM authors WHERE id=1; ... |
| joinedload | 回 | s | SELECT * FROM posts JOIN authors ON ... |
| selectinload | 回 | s | SELECT * FROM posts; SELECT * FROM authors WHERE id IN (...) |

### 考察
- N+1問題が発生する原因:
- joinedloadとselectinloadの違い:
- 実務での推奨手法:
```

---

## 成果物

各課題で以下のファイルを作成してください。

```
hands_on_results/
├── task1_isolation_levels_report.md
├── task2_index_performance_report.md
├── task3_connection_pool_report.md
└── task4_n_plus_one_report.md
```

**評価ポイント**
- 定量的なデータ（クエリ数、実行時間、接続数）
- EXPLAINの実行計画を読み解ける
- 実務での判断基準を示せている
