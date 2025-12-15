# Database Scaling - ケーススタディ

## シナリオ1: レプリケーション遅延による不整合

### 状況
SNSアプリで「投稿が消えた」というバグ報告が多数寄せられています。

**構成**
- Master-Slave構成（非同期レプリケーション）
- 書き込み: Master
- 読み取り: Slave（3台をラウンドロビン）

**問題の再現手順**
1. ユーザーが投稿を作成
2. 投稿一覧ページにリダイレクト
3. 作成した投稿が表示されない（数秒後に表示される）

**調査結果**
```sql
-- Masterでの書き込みログ
2025-01-15 10:00:00.123 INSERT INTO posts (user_id, content) VALUES (123, 'Hello');

-- Slave 1のレプリケーション遅延
SHOW SLAVE STATUS\G
Seconds_Behind_Master: 2
```

### 設問

1. **なぜ投稿がすぐに表示されないのか、レプリケーション遅延のメカニズムを説明してください。**

2. **この問題を解決するために、以下の施策をそれぞれ評価してください。**
   - 同期レプリケーションに変更
   - Read-after-Write Consistency（書き込み後30秒はMasterから読む）
   - Sticky Session（セッション内は同じDBを使う）
   - キャッシュに書き込み、SlaveへのレプリケーションはBestEffort

3. **各解決策のトレードオフ（レスポンスタイム、整合性、実装コスト）を比較してください。**

---

## シナリオ2: Read Replicaの負荷分散失敗

### 状況
アクセス増加に備えてRead Replicaを3台追加しましたが、パフォーマンスが改善しません。

**構成**
- Master 1台、Slave 3台
- 接続プール: pool_size=10（各アプリサーバー）
- アプリサーバー: 10台

**調査結果**
```sql
-- Slave 1の接続数
SELECT count(*) FROM pg_stat_activity;
-- 結果: 100（10台 × 10接続）

-- Slave 2の接続数
SELECT count(*) FROM pg_stat_activity;
-- 結果: 5

-- Slave 3の接続数
SELECT count(*) FROM pg_stat_activity;
-- 結果: 3
```

Slave 1だけに接続が集中しています。

**ロードバランサー設定（HAProxy）**
```
backend db_slaves
    balance roundrobin
    server slave1 db1.example.com:5432 check
    server slave2 db2.example.com:5432 check
    server slave3 db3.example.com:5432 check
```

### 設問

1. **なぜSlave 1だけに接続が集中するのか、接続プールの仕組みを踏まえて説明してください。**

2. **ロードバランサーのbalance設定が`roundrobin`なのに、負荷分散されない理由を分析してください。**

3. **この問題を解決するために、どのような対策が考えられますか？具体的な設定変更を含めて3つ提示してください。**

---

## シナリオ3: Sharding後のクロスシャードクエリ

### 状況
ユーザー数が1億を超えたため、Hash-based Shardingを導入しました。

**Sharding戦略**
```
shard_id = hash(user_id) % 4
Shard 1: user_id % 4 == 0
Shard 2: user_id % 4 == 1
Shard 3: user_id % 4 == 2
Shard 4: user_id % 4 == 3
```

**問題のクエリ**
```python
# タイムラインAPI: フォローしているユーザーの投稿を取得
@app.get("/api/timeline")
def get_timeline(user_id: int):
    # フォローリスト取得
    following_ids = db.query("SELECT following_id FROM follows WHERE user_id = ?", user_id)
    # following_ids = [2, 5, 7, 13, 21, ...] (100人)

    # 各ユーザーの投稿を取得
    posts = []
    for following_id in following_ids:
        shard_id = hash(following_id) % 4
        posts += db[shard_id].query("SELECT * FROM posts WHERE user_id = ? LIMIT 10", following_id)

    return sorted(posts, key=lambda p: p.created_at, reverse=True)[:100]
```

**問題**:
- フォローが100人いる場合、100回のクエリ
- 4つのShardすべてにアクセス

### 設問

1. **このクエリのボトルネックを分析してください。N+1問題とCross-Shard Queryの両方の観点から説明してください。**

2. **Sharding環境でタイムライン機能を実装する場合、以下のアプローチをそれぞれ評価してください。**
   - Fan-out on Write（投稿時に各フォロワーのタイムラインテーブルに書き込む）
   - Fan-out on Read（読み取り時に各フォローユーザーの投稿を取得）
   - 非正規化テーブル（timeline専用のShardを作る）
   - 検索エンジン（Elasticsearch）に投稿を格納

3. **TwitterやInstagramはどのアーキテクチャを採用していると考えられますか？理由も含めて答えてください。**

---

## シナリオ4: Sharding後の分析クエリが遅い

### 状況
Sharding導入後、管理画面の集計クエリが極端に遅くなりました。

**クエリ例**
```sql
-- 全ユーザーの年齢分布
SELECT age, count(*) FROM users GROUP BY age;

-- 国別の登録ユーザー数
SELECT country, count(*) FROM users GROUP BY country;

-- 月別の売上集計
SELECT DATE_TRUNC('month', created_at), SUM(amount) FROM orders GROUP BY 1;
```

**Sharding前**: 5秒
**Sharding後**: 60秒（4つのShardに対してクエリを投げて集約）

### 設問

1. **なぜSharding後に集計クエリが遅くなるのか、説明してください。**

2. **分析クエリとトランザクションクエリの特性の違いを踏まえて、どのようなアーキテクチャが適切ですか？**

3. **以下の解決策をそれぞれ評価してください。**
   - データウェアハウス（BigQuery、Redshift）にデータをETL
   - 集計用のRead Replica（全Shardのデータを複製）
   - OLAP専用DB（ClickHouse、Druid）
   - リアルタイム集計を諦め、バッチ処理で前日分を集計

---

## シナリオ5: CAP定理の選択ミス

### 状況
在庫管理システムで、「在庫数がマイナスになる」「同じ商品が2人に販売される」というバグが発生しています。

**構成**
- DynamoDB（APシステム、Eventual Consistency）
- 在庫数をDynamoDBに保存

**購入処理**
```python
@app.post("/api/purchase")
def purchase(product_id: str, quantity: int):
    # 在庫確認
    product = dynamodb.get_item(TableName='products', Key={'id': product_id})
    stock = product['stock']

    if stock < quantity:
        return {"error": "在庫不足"}

    # 在庫減算
    dynamodb.update_item(
        TableName='products',
        Key={'id': product_id},
        UpdateExpression='SET stock = stock - :qty',
        ExpressionAttributeValues={':qty': quantity}
    )

    return {"message": "購入完了"}
```

**問題**:
- 2人が同時に購入すると、両方が在庫ありと判定される
- 在庫数がマイナスになる

### 設問

1. **なぜDynamoDB（AP）では在庫管理ができないのか、Eventual Consistencyの問題点を説明してください。**

2. **在庫管理に適したデータベースの選択基準を、CAP定理の観点から説明してください。**

3. **以下のシステムは、CPとAPのどちらを選ぶべきですか？理由も含めて答えてください。**
   - チケット予約システム
   - SNSのいいね数
   - 銀行の送金処理
   - リアルタイムチャットのメッセージ
   - ECサイトの商品レビュー数

---

## シナリオ6: Sharding Keyの選択ミス

### 状況
ブログサービスでHash-based Shardingを導入しましたが、Shard 3だけに負荷が集中しています。

**Sharding戦略**
```
shard_id = hash(author_id) % 4
```

**調査結果**
```sql
-- 各Shardのデータ量
Shard 1: 100GB
Shard 2: 120GB
Shard 3: 800GB  ← 突出して大きい
Shard 4: 90GB

-- Shard 3の著者を確認
SELECT author_id, count(*) AS post_count FROM posts GROUP BY author_id ORDER BY post_count DESC LIMIT 10;
-- author_id=42: 100万投稿（有名ブロガー）
-- author_id=178: 80万投稿
```

**問題**:
- 一部の著者が大量に投稿している
- その著者がたまたまShard 3に配置された

### 設問

1. **Hash-based Shardingでも負荷が偏る理由を説明してください。**

2. **この問題を解決するために、以下の対策をそれぞれ評価してください。**
   - Sharding Keyを`post_id`に変更
   - Consistent Hashing導入
   - 有名ブロガーだけ別テーブル（VIP Shard）に分離
   - Shardを8台に増やしてリバランス

3. **理想的なSharding Keyの条件を3つ挙げ、それぞれ説明してください。**

---

## 解答のヒント

各シナリオの解答では、以下の観点を含めて記述してください。

1. **根本原因**: レプリケーション、Sharding、CAP定理の仕組みから説明
2. **トレードオフ**: 各解決策のメリット・デメリット
3. **定量的な効果**: レイテンシ、スループット、整合性
4. **実務での判断基準**: どの規模でどのアーキテクチャを選ぶか

データベーススケーリングは「正解」がなく、トレードオフの選択が重要です。
