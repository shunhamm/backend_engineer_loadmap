# RDBMS Internal

## なぜ重要か
データベースの内部動作を理解していないと、「なぜか遅い」「たまにデッドロックする」「データが不整合になる」問題を解決できない。インデックスの仕組み、トランザクション分離レベル、接続プールの最適化は、シニアエンジニアの必須知識。

---

## 1. Transaction Isolation Levels（トランザクション分離レベル）

### なぜ重要か
分離レベルの設定ミスは、データ不整合の原因No.1。「Read Committed」と「Repeatable Read」の違いを説明できないと、本番で重大なバグを生む。

### 4つの分離レベルと発生する異常

| 分離レベル | Dirty Read | Non-repeatable Read | Phantom Read | パフォーマンス |
|----------|-----------|-------------------|--------------|-----------|
| **Read Uncommitted** | ○発生 | ○発生 | ○発生 | 最速 |
| **Read Committed** | ×防止 | ○発生 | ○発生 | 速い |
| **Repeatable Read** | ×防止 | ×防止 | ○発生（MySQLは防止） | 普通 |
| **Serializable** | ×防止 | ×防止 | ×防止 | 遅い |

### 各異常の具体例

#### Dirty Read（ダーティリード）
未コミットのデータを読み取ってしまう。

```sql
-- Transaction A
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- まだコミットしていない

-- Transaction B（Read Uncommitted）
SELECT balance FROM accounts WHERE id = 1;
-- → 100減った値が見えてしまう

-- Transaction A
ROLLBACK;  -- 取り消し
-- Transaction Bが読んだデータは存在しないことになる
```

#### Non-repeatable Read（反復不可能読み取り）
同じトランザクション内で、同じクエリを2回実行すると異なる結果が返る。

```sql
-- Transaction A
BEGIN;
SELECT balance FROM accounts WHERE id = 1;
-- → 1000

-- Transaction B
BEGIN;
UPDATE accounts SET balance = 900 WHERE id = 1;
COMMIT;

-- Transaction A（同じトランザクション内）
SELECT balance FROM accounts WHERE id = 1;
-- → 900（Read Committed）
-- → 1000（Repeatable Read）
```

#### Phantom Read（ファントムリード）
同じトランザクション内で、範囲検索の結果が変わる。

```sql
-- Transaction A
BEGIN;
SELECT count(*) FROM orders WHERE user_id = 123;
-- → 5件

-- Transaction B
BEGIN;
INSERT INTO orders (user_id, amount) VALUES (123, 1000);
COMMIT;

-- Transaction A（同じトランザクション内）
SELECT count(*) FROM orders WHERE user_id = 123;
-- → 6件（Read Committed, Repeatable Read）
-- → 5件（Serializable, MySQLのRepeatable Read）
```

### データベースごとのデフォルト分離レベル

| データベース | デフォルト分離レベル | 特徴 |
|------------|------------------|------|
| PostgreSQL | Read Committed | Phantom Readを防ぐにはSerializable |
| MySQL (InnoDB) | Repeatable Read | Gap LockでPhantom Readも防止 |
| Oracle | Read Committed | Undo Logで一貫性保証 |
| SQL Server | Read Committed | Snapshot Isolationオプションあり |

### トレードオフ

| 分離レベル | ユースケース | メリット | デメリット |
|----------|------------|---------|----------|
| Read Committed | 通常のWebアプリ | パフォーマンス良好 | 2回読むと値が変わる |
| Repeatable Read | 金融、在庫管理 | 同一トランザクション内で一貫性 | ロック範囲が広い |
| Serializable | 厳密な一貫性が必要 | 完全な分離 | デッドロック頻発 |

### アンチパターン

❌ **すべてのクエリでSerializableを使う**
```python
# 悪い例: 過剰なロック
session.execute(text("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE"))
result = session.execute(text("SELECT * FROM users WHERE id = 1"))
# → 他のトランザクションがブロックされる
```

**対策**: 必要な箇所だけRepeatableまたはSerializable

❌ **Read Committedで在庫管理**
```sql
-- 悪い例: 在庫チェックと減算の間に別トランザクションが介入
BEGIN;
SELECT stock FROM products WHERE id = 1;  -- 10個
-- ← ここで別のトランザクションが9個購入
UPDATE products SET stock = stock - 5 WHERE id = 1;  -- 1個になる（本来は在庫不足のはず）
COMMIT;
```

**対策**: `SELECT ... FOR UPDATE`でロック

---

## 2. Indexing（インデックス）

### なぜ重要か
インデックスのないクエリは、100万行のテーブルで10秒かかるが、インデックスありなら10msで済む。しかし、過剰なインデックスは書き込み速度を低下させる。

### B-Tree Index（最も一般的）

**構造**:
```
         [50]
        /    \
    [25]      [75]
   /   \     /   \
[10] [30] [60] [90]
```

**特徴**:
- 平衡木構造で O(log n) の検索速度
- 範囲検索（`WHERE id BETWEEN 10 AND 50`）が得意
- 等価検索（`WHERE id = 10`）も高速

**ユースケース**:
- Primary Key、Foreign Key
- `WHERE`, `ORDER BY`, `JOIN`で使うカラム

### 複合インデックス（Composite Index）

```sql
CREATE INDEX idx_user_created ON orders (user_id, created_at);
```

**高速化されるクエリ**:
```sql
-- ○ 高速（インデックス使用）
SELECT * FROM orders WHERE user_id = 123;
SELECT * FROM orders WHERE user_id = 123 AND created_at > '2025-01-01';
SELECT * FROM orders WHERE user_id = 123 ORDER BY created_at;

-- × 遅い（インデックス不使用）
SELECT * FROM orders WHERE created_at > '2025-01-01';  -- user_idが先頭にないため
```

**左端一致の原則**:
- `(user_id, created_at)` のインデックスは、`user_id`単体でも使える
- しかし、`created_at`単体では使えない

### Covering Index（カバリングインデックス）

```sql
-- 通常のインデックス
CREATE INDEX idx_user ON orders (user_id);

-- カバリングインデックス（取得カラムをインデックスに含める）
CREATE INDEX idx_user_covering ON orders (user_id) INCLUDE (amount, created_at);

-- このクエリがインデックスだけで完結（テーブルアクセス不要）
SELECT user_id, amount, created_at FROM orders WHERE user_id = 123;
```

### トレードオフ

| インデックス数 | 読み取り | 書き込み | ストレージ | 推奨 |
|------------|---------|---------|-----------|------|
| 少ない（1-2個） | 遅い | 速い | 小さい | 書き込み多 |
| 適量（3-5個） | 速い | 普通 | 適切 | バランス型 |
| 多い（10個以上） | 速い | 遅い | 大きい | 読み取り専用 |

### アンチパターン

❌ **すべてのカラムにインデックスを張る**
```sql
-- 悪い例
CREATE INDEX idx_name ON users (name);
CREATE INDEX idx_email ON users (email);
CREATE INDEX idx_age ON users (age);
CREATE INDEX idx_country ON users (country);
...
-- → INSERTのたびに全インデックス更新でパフォーマンス劣化
```

**対策**: 実際のクエリパターンを分析し、必要なインデックスのみ

❌ **複合インデックスの順序を誤る**
```sql
-- 悪い例: 選択性の低いカラムを先頭に
CREATE INDEX idx_status_user ON orders (status, user_id);
-- statusは "pending", "completed" の2値のみ（選択性が低い）

-- 良い例: 選択性の高いカラムを先頭に
CREATE INDEX idx_user_status ON orders (user_id, status);
-- user_idは数万〜数百万の値（選択性が高い）
```

❌ **関数をカラムに適用したクエリ**
```sql
-- 悪い例: インデックスが使われない
SELECT * FROM users WHERE LOWER(email) = 'test@example.com';

-- 良い例: 関数インデックスを作成（PostgreSQL）
CREATE INDEX idx_email_lower ON users (LOWER(email));
```

---

## 3. Connection Pooling（接続プール）

### なぜ重要か
データベース接続の確立は高コスト（TCP 3-way handshake + 認証で50ms）。接続プールなしでは、1リクエスト = 1接続確立で大幅な遅延。

### 接続プールの仕組み

```
[App Server]
  ├─ Connection Pool (10 connections)
  │   ├─ Conn 1 → [Database]
  │   ├─ Conn 2 → [Database]
  │   ├─ Conn 3 → [Database]
  │   ...
  │   └─ Conn 10 → [Database]
  └─ Request Queue
```

**動作**:
1. リクエストが来る
2. プールから空いている接続を取得（または待機）
3. クエリ実行
4. 接続をプールに返却（closeしない）

### 接続プールのパラメータ

#### pool_size（最小接続数）
```python
engine = create_engine(DATABASE_URL, pool_size=10)
```
- 常に維持される接続数
- アプリ起動時に確立される

#### max_overflow（追加接続数）
```python
engine = create_engine(DATABASE_URL, pool_size=10, max_overflow=20)
```
- pool_sizeを超えた場合に追加で作成できる接続数
- 合計最大接続数 = pool_size + max_overflow

#### pool_timeout（待機タイムアウト）
```python
engine = create_engine(DATABASE_URL, pool_timeout=30)
```
- 接続が空くまで待つ時間（秒）
- タイムアウトすると `TimeoutError`

### 接続プールサイズの決め方

**公式**:
```
pool_size = (CPU Core数 × 2) + ディスク数
```

**例**:
- 4コアCPU、SSD 1台 → `pool_size = (4 × 2) + 1 = 9`
- 8コアCPU、SSD 2台 → `pool_size = (8 × 2) + 2 = 18`

**根拠**:
- CPUバウンドな処理: コア数程度
- I/Oバウンドな処理（DB）: コア数の2倍
- ディスク数を加算（並列I/O）

### トレードオフ

| 設定 | メリット | デメリット | 適用シーン |
|------|---------|-----------|----------|
| 小さいプール（5-10） | DB負荷が低い、メモリ節約 | リクエストが待機 | 小規模アプリ |
| 大きいプール（50-100） | 待機時間なし | DB接続数上限に到達 | 大規模アプリ |
| 無制限（max_overflow=無限） | 柔軟 | DB過負荷でクラッシュ | NG |

### アンチパターン

❌ **接続プールを使わない**
```python
# 悪い例
def get_user(user_id):
    conn = psycopg2.connect(dsn)  # 毎回接続確立（50ms）
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
    result = cursor.fetchone()
    conn.close()
    return result
```

**対策**: SQLAlchemyなどのORM、または接続プールライブラリ

❌ **接続をcloseし忘れる（リーク）**
```python
# 悪い例
conn = pool.getconn()
cursor = conn.cursor()
cursor.execute("SELECT * FROM users")
# conn.close()を忘れる → プールが枯渇
```

**対策**: `try-finally`または`with`文

```python
# 良い例
with pool.getconn() as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users")
    # 自動的にプールに返却
```

❌ **pool_sizeをDBの最大接続数より大きく設定**
```python
# PostgreSQLの最大接続数: 100
# アプリサーバー3台、pool_size=50
# → 50 × 3 = 150接続（上限超過）

# 良い例
# pool_size = 100 / 3 = 33（1台あたり）
```

---

## 4. 実務での典型的な問題

### ケース1: N+1問題
**症状**: 1000件のユーザーを取得するのに1000回クエリが実行される
**原因**: Lazy Loadingでリレーションを個別取得
```python
# 悪い例
users = session.query(User).all()  # 1回
for user in users:
    print(user.posts)  # 1000回のクエリ
```

**解決**: Eager Loading
```python
# 良い例
users = session.query(User).options(joinedload(User.posts)).all()  # 1回
```

### ケース2: ロックタイムアウト
**症状**: `Lock wait timeout exceeded`エラー
**原因**: 長時間トランザクション、デッドロック
**解決**: トランザクションを短く、`SELECT ... FOR UPDATE NOWAIT`

### ケース3: インデックスが効かない
**症状**: `EXPLAIN`で `Seq Scan`（全表走査）
**原因**: 関数適用、暗黙の型変換、インデックスの左端一致違反
**解決**: インデックスの再設計、クエリの書き換え

---

## まとめ: 判断のポイント

1. **分離レベルはユースケース次第**
   - 通常: Read Committed
   - 金融・在庫: Repeatable Read + `SELECT ... FOR UPDATE`

2. **インデックスは実クエリを分析してから作成**
   - `EXPLAIN ANALYZE`で実行計画を確認
   - 選択性の高いカラムを先頭に

3. **接続プールサイズはCPUコア数ベース**
   - `pool_size = (CPUコア × 2) + ディスク数`
   - DBの最大接続数を超えないよう調整

4. **N+1問題はEager Loadingで解決**
   - ORM使用時は必ず意識する
