# RDBMS Internal - ケーススタディ

## シナリオ1: 在庫管理システムのデータ不整合

### 状況
ECサイトの在庫管理システムで、「在庫数がマイナスになる」というバグが報告されました。

**テーブル構造**
```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    stock INT NOT NULL
);

INSERT INTO products (name, stock) VALUES ('商品A', 10);
```

**在庫減算処理（Python + SQLAlchemy）**
```python
# 分離レベル: Read Committed（デフォルト）
@app.post("/api/purchase")
def purchase(product_id: int, quantity: int):
    with SessionLocal() as db:
        # 在庫確認
        product = db.query(Product).filter(Product.id == product_id).first()

        if product.stock < quantity:
            raise HTTPException(status_code=400, detail="在庫不足")

        # 在庫減算
        product.stock -= quantity
        db.commit()

        return {"message": "購入完了", "remaining_stock": product.stock}
```

**負荷テスト**
```bash
# 同時に20リクエスト（各5個購入）
ab -n 20 -c 20 -p data.json http://localhost:8000/api/purchase
```

**結果**
```sql
SELECT stock FROM products WHERE id = 1;
-- 結果: -15（在庫がマイナスになった）
```

### 設問

1. **なぜ在庫チェックをしているのに、在庫がマイナスになるのか、Read Committedの動作を踏まえて説明してください。**

2. **この問題を解決するために、以下の施策をそれぞれ評価してください。**
   - トランザクション分離レベルをSerializableに変更
   - `SELECT ... FOR UPDATE`を使用
   - 楽観的ロック（Optimistic Locking）を実装
   - `UPDATE products SET stock = stock - :quantity WHERE id = :id AND stock >= :quantity`の原子的更新

3. **各解決策のトレードオフ（パフォーマンス、デッドロックリスク、実装コスト）を比較してください。**

---

## シナリオ2: バンキングアプリの送金処理

### 状況
銀行の送金システムで、「送金元の残高は減ったが、送金先の残高が増えていない」という重大なバグが発生しました。

**テーブル構造**
```sql
CREATE TABLE accounts (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL,
    balance DECIMAL(10, 2) NOT NULL
);

INSERT INTO accounts (user_id, balance) VALUES (1, 1000.00);
INSERT INTO accounts (user_id, balance) VALUES (2, 500.00);
```

**送金処理**
```python
@app.post("/api/transfer")
def transfer(from_account: int, to_account: int, amount: float):
    with SessionLocal() as db:
        try:
            # 送金元から減算
            sender = db.query(Account).filter(Account.id == from_account).first()
            sender.balance -= amount
            db.commit()

            # 送金先に加算
            receiver = db.query(Account).filter(Account.id == to_account).first()
            receiver.balance += amount
            db.commit()

            return {"message": "送金完了"}
        except Exception as e:
            db.rollback()
            raise HTTPException(status_code=500, detail=str(e))
```

**発生したエラー**
```
# 送金先の更新時にネットワークエラー
NetworkError: Connection lost to database
```

**結果**
```sql
SELECT * FROM accounts;
-- id=1: 900.00（100減った）
-- id=2: 500.00（増えていない）
```

### 設問

1. **このコードの問題点を、トランザクションの原子性（Atomicity）の観点から説明してください。**

2. **なぜ`db.rollback()`があるのに、データ不整合が発生したのですか？**

3. **正しいトランザクション設計に修正してください。具体的なコードを示してください。**

4. **この送金処理に適切なトランザクション分離レベルはどれですか？理由も含めて答えてください。**

---

## シナリオ3: クエリが遅いのにインデックスがある

### 状況
ユーザー検索APIが遅いため、インデックスを追加しましたが、改善されません。

**テーブル構造**
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255),
    created_at TIMESTAMP,
    status VARCHAR(20)
);

-- インデックス作成
CREATE INDEX idx_email ON users (email);
CREATE INDEX idx_created ON users (created_at);
CREATE INDEX idx_status ON users (status);

-- データ: 1000万件
```

**遅いクエリ**
```sql
-- 1. メールアドレスの部分一致検索
SELECT * FROM users WHERE email LIKE '%@gmail.com';
-- 実行時間: 8秒

-- 2. 作成日時の計算
SELECT * FROM users WHERE DATE(created_at) = '2025-01-15';
-- 実行時間: 6秒

-- 3. 複数条件（OR）
SELECT * FROM users WHERE status = 'active' OR status = 'pending';
-- 実行時間: 5秒
```

**EXPLAIN結果**
```sql
EXPLAIN SELECT * FROM users WHERE email LIKE '%@gmail.com';
-- Seq Scan on users (cost=0.00..180000.00 rows=500000 width=256)
```

### 設問

1. **なぜインデックスがあるのに、これらのクエリが遅いのか、それぞれの理由を説明してください。**

2. **各クエリを高速化するために、どのように修正すべきですか？具体的な解決策を示してください。**
   - クエリ1: LIKE '%@gmail.com'
   - クエリ2: DATE(created_at)
   - クエリ3: OR条件

3. **以下のクエリでは、どのインデックスが使われますか？また、複合インデックスを追加する場合の最適な順序を答えてください。**
```sql
SELECT * FROM users
WHERE status = 'active'
  AND created_at > '2025-01-01'
ORDER BY created_at DESC
LIMIT 100;
```

---

## シナリオ4: 接続プール枯渇による障害

### 状況
本番環境でアクセス急増時に、突然すべてのAPIが `500 Internal Server Error` を返すようになりました。

**構成**
```python
# アプリサーバー: 3台
# データベース: PostgreSQL（max_connections=100）

# 接続プール設定
engine = create_engine(
    DATABASE_URL,
    pool_size=30,
    max_overflow=10
)
```

**エラーログ**
```
sqlalchemy.exc.TimeoutError: QueuePool limit of size 30 overflow 10 reached, connection timed out
```

**調査結果**
```sql
-- PostgreSQL側の接続数
SELECT count(*) FROM pg_stat_activity WHERE datname = 'mydb';
-- 結果: 120（3台 × 40接続）

-- 実行中のクエリ
SELECT pid, state, wait_event, query_start, state_change, query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY state_change;

-- 結果: 80件の接続が "idle in transaction" 状態で30分以上放置
```

**問題のコード**
```python
@app.get("/api/stats")
def get_stats():
    db = SessionLocal()
    # 重いクエリ（30秒）
    result = db.execute(text("SELECT count(*) FROM large_table"))

    # 外部API呼び出し（5秒）
    response = requests.get("https://external-api.example.com")

    # ビジネスロジック（複雑な計算、3秒）
    data = process_data(result)

    db.close()
    return {"stats": data}
```

### 設問

1. **なぜ80件の接続が "idle in transaction" 状態になったのか、トランザクションのライフサイクルを踏まえて説明してください。**

2. **接続プールの設定値（pool_size=30, max_overflow=10）は適切ですか？3台のアプリサーバーとmax_connections=100の関係から評価してください。**

3. **上記のコードの問題点を指摘し、修正してください。**

4. **接続プール枯渇を防ぐために、以下の施策をそれぞれ評価してください。**
   - pool_sizeを増やす（30→50）
   - pool_timeoutを短くする（30秒→5秒）
   - 外部API呼び出しをトランザクション外に移動
   - 重いクエリを読み取り専用レプリカに分散

---

## シナリオ5: デッドロックの発生

### 状況
注文処理システムで、同時注文が多い時間帯にデッドロックエラーが頻発します。

**テーブル構造**
```sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL,
    total DECIMAL(10, 2)
);

CREATE TABLE order_items (
    id SERIAL PRIMARY KEY,
    order_id INT REFERENCES orders(id),
    product_id INT NOT NULL,
    quantity INT NOT NULL
);

CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    stock INT NOT NULL
);
```

**注文処理**
```python
@app.post("/api/order")
def create_order(user_id: int, items: List[dict]):
    with SessionLocal() as db:
        # 1. 注文作成
        order = Order(user_id=user_id, total=0)
        db.add(order)
        db.flush()

        total = 0
        for item in items:
            # 2. 在庫確認と減算
            product = db.query(Product).filter(Product.id == item['product_id']).with_for_update().first()
            if product.stock < item['quantity']:
                raise HTTPException(status_code=400, detail="在庫不足")

            product.stock -= item['quantity']

            # 3. 注文明細作成
            order_item = OrderItem(
                order_id=order.id,
                product_id=item['product_id'],
                quantity=item['quantity']
            )
            db.add(order_item)
            total += item['quantity'] * product.price

        order.total = total
        db.commit()
```

**エラーログ**
```
Deadlock detected
DETAIL: Process 1234 waits for ShareLock on transaction 5678; blocked by process 5679.
Process 5679 waits for ShareLock on transaction 1234; blocked by process 1234.
```

**再現シナリオ**
```
# ユーザーA: 商品1→商品2の順で購入
# ユーザーB: 商品2→商品1の順で購入（同時）
```

### 設問

1. **なぜデッドロックが発生するのか、2つのトランザクションのロック取得順序を図示して説明してください。**

2. **このデッドロックを防ぐために、どのようにコードを修正すべきですか？具体的な解決策を2つ提示してください。**

3. **`with_for_update()`の代わりに`with_for_update(nowait=True)`を使った場合、どうなりますか？メリットとデメリットを説明してください。**

---

## シナリオ6: N+1問題によるパフォーマンス劣化

### 状況
ブログ記事一覧APIで、記事が増えるにつれて応答時間が線形に増加しています。

**テーブル構造**
```sql
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255),
    author_id INT NOT NULL
);

CREATE TABLE authors (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

-- データ: posts 10000件, authors 100件
```

**遅いコード（Flask + SQLAlchemy）**
```python
@app.get("/api/posts")
def get_posts():
    posts = db.session.query(Post).limit(100).all()

    result = []
    for post in posts:
        result.append({
            "id": post.id,
            "title": post.title,
            "author": post.author.name  # ← ここで毎回クエリが発生
        })

    return {"posts": result}
```

**ログ（SQLAlchemy echo=True）**
```sql
SELECT * FROM posts LIMIT 100;
SELECT * FROM authors WHERE id = 1;
SELECT * FROM authors WHERE id = 2;
SELECT * FROM authors WHERE id = 3;
...
SELECT * FROM authors WHERE id = 100;
-- 合計101回のクエリ
```

**パフォーマンス**
```
100件取得: 500ms
1000件取得: 5000ms
10000件取得: 50秒（タイムアウト）
```

### 設問

1. **N+1問題がなぜ発生するのか、ORMのLazy Loadingの仕組みを説明してください。**

2. **この問題を解決するために、Eager Loadingを実装してください。SQLAlchemyの`joinedload`または`selectinload`を使ったコードを示してください。**

3. **`joinedload`と`selectinload`の違いを、発行されるSQLと適用シーンの観点から説明してください。**

4. **N+1問題を検出するために、どのような監視・デバッグ手法がありますか？3つ挙げてください。**

---

## 解答のヒント

各シナリオの解答では、以下の観点を含めて記述してください。

1. **根本原因**: DBの内部動作（ロック、トランザクション、インデックス）から説明
2. **トレードオフ**: 各解決策のメリット・デメリット
3. **定量的な効果**: クエリ数、実行時間、ロック待機時間など
4. **実務での判断基準**: どの状況でどの手法を選ぶか

データベースは「動けば良い」ではなく、「なぜそう動くか」を理解することが重要です。
