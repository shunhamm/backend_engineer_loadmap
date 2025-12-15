# Database Scaling

## なぜ重要か
「データベースがボトルネック」は、スケーリング問題の最頻出原因。Replication、Sharding、CAP定理を理解していないと、アクセス増加時に適切な設計判断ができない。シニアエンジニアは「いつスケールアウトすべきか」「どのアーキテクチャを選ぶべきか」を判断できる必要がある。

---

## 1. Vertical Scaling vs Horizontal Scaling

### Vertical Scaling（スケールアップ）
サーバーのスペックを上げる。

**メリット**:
- 実装が簡単（アプリ側の変更不要）
- データ整合性が保たれる（シングルマスター）
- トランザクションが単純

**デメリット**:
- 上限がある（物理的な限界）
- コストが指数関数的に増加
- 単一障害点（SPOF）

### Horizontal Scaling（スケールアウト）
サーバー台数を増やす。

**メリット**:
- 理論上無限にスケール可能
- コストが線形
- 冗長性が高い（1台が故障しても継続）

**デメリット**:
- 実装が複雑（Sharding、レプリケーション遅延）
- データ整合性の担保が難しい
- 分散トランザクションのコスト

### トレードオフ

| 規模 | 推奨アプローチ | 理由 |
|------|------------|------|
| 〜10万PV/日 | Vertical Scaling | シンプル、コスト低 |
| 10万〜100万PV/日 | Vertical + Read Replica | 読み取り分散で十分 |
| 100万PV/日〜 | Horizontal Scaling (Sharding) | スケールアウト必須 |

---

## 2. Replication（レプリケーション）

### Master-Slave構成（Primary-Replica）

```
[Master DB]
   ├─ Write
   └─ Replication →
        ├─ [Slave 1] (Read)
        ├─ [Slave 2] (Read)
        └─ [Slave 3] (Read)
```

**動作**:
1. アプリがMasterに書き込み
2. MasterがBinlogをSlaveに送信
3. Slaveが非同期でBinlogを適用

### レプリケーション方式

#### 非同期レプリケーション（Asynchronous）
- Masterは即座にリターン
- Slaveへの反映は遅延
- **レプリケーション遅延**（Replication Lag）が発生

#### 同期レプリケーション（Synchronous）
- Slaveへの反映を待ってからリターン
- レスポンスが遅くなる
- データ整合性が保証される

#### 半同期レプリケーション（Semi-synchronous）
- 少なくとも1台のSlaveへの反映を待つ
- 可用性と整合性のバランス

### トレードオフ

| 方式 | レスポンスタイム | 整合性 | 可用性 | 適用シーン |
|------|--------------|-------|-------|----------|
| 非同期 | 速い（10ms） | 弱い | 高い | 一般的なWebアプリ |
| 同期 | 遅い（100ms〜） | 強い | 低い | 金融、重要データ |
| 半同期 | 普通（50ms） | 普通 | 普通 | バランス型 |

### レプリケーション遅延の影響

**問題**:
```python
# ユーザーが投稿を作成
post = create_post(user_id=123, content="Hello")  # Masterに書き込み

# すぐに投稿一覧を取得（Slaveから読み取り）
posts = get_posts(user_id=123)  # レプリケーション遅延で新しい投稿が見えない
```

**対策**:
1. **Read-after-Write Consistency**: 自分が書いたデータはMasterから読む
2. **Session Consistency**: セッション内では同じSlave（またはMaster）を使う
3. **Monotonic Reads**: 一度読んだデータは、それより古いデータを返さない

### アンチパターン

❌ **すべての読み取りをSlaveに振る**
```python
# 悪い例
user = db_master.create_user(name="Alice")  # Masterに書き込み
user_data = db_slave.get_user(user.id)  # Slaveから読み取り → まだ反映されていない
```

**対策**: Sticky Session（書き込み後30秒はMasterから読む）

❌ **Slaveが停止してもフェイルオーバーしない**
- 対策: HAProxy、ProxySQL、PgPoolなどで自動フェイルオーバー

---

## 3. Sharding（シャーディング）

### なぜShardingが必要か
- 1台のDBに格納できるデータ量の限界（TB単位）
- 単一テーブルのサイズがインデックスに収まらない
- 書き込みもスケールアウトしたい

### Sharding戦略

#### Range-based Sharding（範囲ベース）
```
Shard 1: user_id 1 〜 1,000,000
Shard 2: user_id 1,000,001 〜 2,000,000
Shard 3: user_id 2,000,001 〜 3,000,000
```

**メリット**:
- 範囲クエリが効率的（`WHERE user_id BETWEEN 1 AND 1000000`）

**デメリット**:
- ホットスポット（新規ユーザーがShard 3に集中）
- リバランスが難しい

#### Hash-based Sharding（ハッシュベース）
```
shard_id = hash(user_id) % shard_count
```

**メリット**:
- データ分布が均等
- ホットスポットが発生しにくい

**デメリット**:
- 範囲クエリが効かない
- Shard数変更時にリハッシュが必要

#### Directory-based Sharding（ディレクトリベース）
```
user_id → lookup_table → shard_id
```

**メリット**:
- 柔軟なSharding戦略
- リバランスが容易

**デメリット**:
- Lookup Tableが単一障害点
- Lookup Table自体がボトルネック

### Sharding Key（シャードキー）の選び方

**良いシャードキー**:
- 均等に分散する（`user_id`, `order_id`）
- クエリで頻繁に使われる
- 変更されない

**悪いシャードキー**:
- 偏りがある（`country`, `gender`）
- 時系列（`created_at`）→ 新しいデータが1つのShardに集中

### Cross-Shard Query（クロスシャードクエリ）

**問題**:
```sql
-- Shard 1, 2, 3すべてにクエリを投げる必要がある
SELECT * FROM users WHERE age > 25 ORDER BY created_at LIMIT 100;
```

**対策**:
1. **アプリケーション層で集約**: 各Shardから取得してマージ
2. **非正規化**: Shardをまたぐデータを複製
3. **Denormalization Table**: 検索用の別テーブル（Elasticsearch）

### トレードオフ

| 戦略 | データ分布 | 範囲クエリ | リバランス | 適用シーン |
|------|----------|----------|---------|----------|
| Range-based | 不均等になりやすい | 効率的 | 難しい | ログデータ、時系列 |
| Hash-based | 均等 | 非効率 | 難しい（リハッシュ） | ユーザーデータ |
| Directory-based | 均等 | 柔軟 | 容易 | 大規模システム |

### アンチパターン

❌ **Shardingなしで1000万ユーザーを1台のDBに格納**
- インデックスがメモリに収まらない
- クエリが遅延（数秒〜数十秒）

❌ **Shardをまたぐトランザクション**
```python
# 悪い例: ユーザーAとユーザーBが異なるShardにいる
BEGIN;
UPDATE users SET balance = balance - 100 WHERE id = 1;  # Shard 1
UPDATE users SET balance = balance + 100 WHERE id = 2000001;  # Shard 2
COMMIT;  # 分散トランザクションは複雑
```

**対策**: Saga Pattern、2PC（Two-Phase Commit）

---

## 4. CAP定理

### 概念
分散システムでは以下の3つを同時に満たすことは不可能。

- **Consistency（整合性）**: すべてのノードが同じデータを返す
- **Availability（可用性）**: すべてのリクエストに応答する
- **Partition Tolerance（分断耐性）**: ネットワーク障害があっても動作する

### 現実のトレードオフ

**ネットワーク分断は避けられない**ため、実際は**CPまたはAP**の選択。

#### CP（Consistency + Partition Tolerance）
- ネットワーク分断時に一部のノードを停止
- データ整合性を優先
- 例: HBase、MongoDB（strong consistency）、Etcd

**ユースケース**: 金融、在庫管理

#### AP（Availability + Partition Tolerance）
- ネットワーク分断時も全ノードが応答
- 最終的に整合性を保証（Eventual Consistency）
- 例: Cassandra、DynamoDB、Riak

**ユースケース**: SNS、メッセージング、分析

### Eventual Consistency（結果整合性）

**例**: Twitterのフォロワー数
```
# ユーザーAがフォロー
Aのフォロー数: 100 → 101 (即座に反映)
Bのフォロワー数: 500 → 501 (数秒後に反映)
```

**許容できるシーン**:
- SNSのいいね数、フォロワー数
- 閲覧数、ランキング

**許容できないシーン**:
- 銀行の残高
- 在庫数
- チケット予約

### トレードオフ

| システム | 優先度 | 整合性モデル | 適用シーン |
|---------|-------|------------|----------|
| CP | Consistency | Strong Consistency | 金融、在庫 |
| AP | Availability | Eventual Consistency | SNS、ログ |

### アンチパターン

❌ **すべてのデータをStrong Consistencyで扱う**
- SNSのいいね数を厳密に管理 → 不要なオーバーヘッド

❌ **在庫数をEventual Consistencyで扱う**
- 2人が最後の1つの商品を同時購入 → ダブルブッキング

---

## 5. N+1問題とデータベーススケーリング

### N+1問題の再確認
```python
# 悪い例
users = db.query("SELECT * FROM users LIMIT 100")
for user in users:
    posts = db.query("SELECT * FROM posts WHERE user_id = ?", user.id)  # 100回
```

**スケーリング時の影響**:
- Read Replicaが10台あっても、N+1問題があると遅い
- 接続プールが枯渇

### 対策

1. **Eager Loading（JOINまたはIN句）**
```python
posts = db.query("SELECT * FROM posts WHERE user_id IN (1, 2, 3, ...)")
```

2. **DataLoader（GraphQL）**
- バッチ化して1クエリにまとめる

3. **キャッシュ**
- RedisにユーザーごとのPostをキャッシュ

---

## まとめ: 判断のポイント

1. **読み取り多 → Read Replica**
   - 書き込み:読み取り = 1:10以上なら効果的

2. **書き込みもスケール → Sharding**
   - 1億ユーザー超えたら検討

3. **データ整合性 → CP（同期レプリケーション、Serializable）**
   - 金融、在庫管理

4. **可用性重視 → AP（非同期レプリケーション、Eventual Consistency）**
   - SNS、ログ、分析

5. **N+1問題は最優先で解決**
   - スケーリング前に必ず対処

6. **Cross-Shard Queryは避ける**
   - 非正規化、検索エンジン（Elasticsearch）併用
