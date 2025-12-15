# Observability

## なぜ重要か
「なぜか遅い」「たまにエラーが出る」を解決できるかが、ジュニアとシニアの最大の違い。Logging、Tracing、Metricsの3本柱を理解し、SLO/SLAで目標を定義できる必要がある。

---

## 1. Observability の3本柱

### Logging（ログ）
**「何が起こったか」を記録**

```json
{
  "timestamp": "2025-01-15T10:00:00Z",
  "level": "error",
  "message": "Database connection failed",
  "user_id": 123,
  "error": "ECONNREFUSED"
}
```

**ユースケース**:
- エラー調査
- セキュリティ監査
- ビジネスイベント

### Metrics（メトリクス）
**「システムの状態」を数値化**

```
# API レスポンスタイム
http_request_duration_seconds{method="GET", endpoint="/api/user"} 0.025

# データベース接続数
db_connections_active{database="postgres"} 15
```

**ユースケース**:
- パフォーマンス監視
- キャパシティプランニング
- アラート

### Tracing（トレーシング）
**「リクエストの流れ」を追跡**

```
[API Gateway] 100ms
  └─ [Auth Service] 20ms
  └─ [User Service] 50ms
       └─ [Database] 30ms
```

**ユースケース**:
- 分散システムのボトルネック特定
- マイクロサービス間の依存関係

### トレードオフ

| 種類 | 保存容量 | 検索速度 | 用途 |
|------|---------|---------|------|
| Logging | 大きい（TB単位） | 遅い | エラー調査 |
| Metrics | 小さい（GB単位） | 速い | リアルタイム監視 |
| Tracing | 中（サンプリング） | 普通 | ボトルネック特定 |

---

## 2. Structured Logging（構造化ログ）

### なぜ重要か
プレーンテキストログは検索・集計が困難。JSON形式で構造化すると、Elasticsearch等で高速検索できる。

### 悪い例（プレーンテキスト）

```javascript
console.log('User 123 logged in from 192.168.1.1');
console.log('User 123 purchased item 456 for $100');
```

**問題**:
- 正規表現でパースが必要
- フィールドが不明確

### 良い例（構造化ログ）

```javascript
const logger = require('winston');

logger.info('User logged in', {
  user_id: 123,
  ip: '192.168.1.1',
  event: 'login'
});

logger.info('Purchase completed', {
  user_id: 123,
  item_id: 456,
  amount: 100,
  event: 'purchase'
});
```

**メリット**:
- Elasticsearchで`user_id:123`で検索
- 集計クエリが容易

### ログレベル

| レベル | 用途 | 本番での量 |
|-------|------|----------|
| DEBUG | 開発時のデバッグ | 出力しない |
| INFO | 通常のイベント | 普通 |
| WARN | 警告（続行可能） | 少ない |
| ERROR | エラー（対応必要） | 最小限 |
| FATAL | システム停止 | 最小限 |

### アンチパターン

❌ **本番でDEBUGログを出力**
- ストレージが枯渇
- 対策: 環境変数で`LOG_LEVEL=INFO`

❌ **機密情報をログに出力**
```javascript
// 悪い例
logger.info('User logged in', {
  email: 'user@example.com',
  password: 'secret123'  // NG
});
```

---

## 3. Distributed Tracing（分散トレーシング）

### なぜ重要か
マイクロサービスでは、1リクエストが複数サービスを経由する。どこがボトルネックかを特定するために必須。

### OpenTelemetryの例

```javascript
const { trace } = require('@opentelemetry/api');

app.get('/api/user/:id', async (req, res) => {
  const tracer = trace.getTracer('user-service');
  const span = tracer.startSpan('get_user');

  try {
    // DB取得
    const dbSpan = tracer.startSpan('db_query', { parent: span });
    const user = await db.query('SELECT * FROM users WHERE id = ?', req.params.id);
    dbSpan.end();

    // 外部API呼び出し
    const apiSpan = tracer.startSpan('external_api', { parent: span });
    const profile = await fetch(`https://api.example.com/profile/${req.params.id}`);
    apiSpan.end();

    res.json({ user, profile });
  } finally {
    span.end();
  }
});
```

**Jaeger/Zipkinでの表示**:
```
[user-service] 150ms
  ├─ [db_query] 30ms
  └─ [external_api] 100ms
```

---

## 4. SLO / SLA

### SLI（Service Level Indicator）
**測定可能な指標**

例:
- 可用性: リクエストの99.9%が成功
- レイテンシ: リクエストの95%が100ms以内
- スループット: 1000 req/s

### SLO（Service Level Objective）
**内部目標**

例:
- 可用性: 99.9%（月間43分のダウンタイム許容）
- レイテンシ: p95 < 100ms
- エラー率: 0.1%未満

### SLA（Service Level Agreement）
**顧客との契約**

例:
- 可用性: 99.9%以上を保証
- 未達成時: 利用料の10%返金

### Error Budget（エラーバジェット）

**計算例**:
```
SLO: 99.9%
→ ダウンタイム許容: 0.1%
→ 月間: 30日 × 0.1% = 43分

現在の可用性: 99.95%
→ 残りエラーバジェット: 21.5分
```

**使い方**:
- エラーバジェットが残っている → 新機能デプロイOK
- エラーバジェットが尽きた → 安定化に専念

---

## 5. Metrics の種類

### Counter（カウンター）
**増加のみ**

```
http_requests_total{method="GET", status="200"} 1000
```

### Gauge（ゲージ）
**増減する値**

```
memory_usage_bytes 1024000000
cpu_usage_percent 45.2
```

### Histogram（ヒストグラム）
**分布を記録**

```
http_request_duration_seconds_bucket{le="0.1"} 950
http_request_duration_seconds_bucket{le="0.5"} 990
http_request_duration_seconds_bucket{le="1.0"} 1000
```

**p95, p99の計算が可能**

---

## 6. アラート設計

### Golden Signals（4つの黄金シグナル）

1. **Latency（レイテンシ）**: レスポンスタイム
2. **Traffic（トラフィック）**: リクエスト数
3. **Errors（エラー）**: エラー率
4. **Saturation（飽和度）**: リソース使用率

### アラート例

```yaml
# Prometheus Alert
groups:
  - name: api_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        annotations:
          summary: "Error rate > 5% for 5 minutes"

      - alert: HighLatency
        expr: histogram_quantile(0.95, http_request_duration_seconds_bucket) > 1.0
        for: 10m
        annotations:
          summary: "p95 latency > 1s for 10 minutes"
```

---

## まとめ: 判断のポイント

1. **ログは構造化（JSON）**
   - Elasticsearchで検索

2. **本番はINFOレベル以上**
   - DEBUGは出力しない

3. **分散トレーシングでボトルネック特定**
   - OpenTelemetry + Jaeger

4. **SLO/SLAで目標を定義**
   - Error Budgetで判断

5. **Golden Signalsでアラート**
   - Latency, Traffic, Errors, Saturation
