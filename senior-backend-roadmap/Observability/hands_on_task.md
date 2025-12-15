# Observability - 実践課題

## 課題1: 構造化ログを実装する

### 目的
プレーンテキストからJSON形式に変更し、Elasticsearchで検索できるようにする。

### タスク

**Step 1: Winstonで構造化ログ**
```javascript
const winston = require('winston');

const logger = winston.createLogger({
  format: winston.format.json(),
  transports: [
    new winston.transports.Console()
  ]
});

app.get('/api/user/:id', (req, res) => {
  logger.info('User request', {
    user_id: req.params.id,
    endpoint: '/api/user',
    method: 'GET'
  });

  const user = getUser(req.params.id);
  res.json(user);
});
```

**Step 2: ログレベルを環境変数で制御**
```javascript
const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info'
});
```

### 実験レポート
```markdown
## 構造化ログ実験レポート

### Before（プレーンテキスト）
```
User 123 logged in
```

### After（JSON）
```json
{
  "timestamp": "2025-01-15T10:00:00Z",
  "level": "info",
  "message": "User logged in",
  "user_id": 123
}
```

### 考察
- 検索性の向上:
- 集計の容易さ:
```

---

## 課題2: Prometheusでメトリクスを収集する

### 目的
APIのレスポンスタイム、エラー率を可視化する。

### タスク

**Step 1: prom-clientでメトリクス実装**
```javascript
const client = require('prom-client');

const httpDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code']
});

app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    httpDuration.labels(req.method, req.route?.path || 'unknown', res.statusCode).observe(duration);
  });
  next();
});

app.get('/metrics', async (req, res) => {
  res.set('Content-Type', client.register.contentType);
  res.end(await client.register.metrics());
});
```

**Step 2: Prometheusで収集**
```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'api'
    static_configs:
      - targets: ['localhost:3000']
```

**Step 3: Grafanaで可視化**
- p95レイテンシのグラフ
- エラー率のグラフ

---

## 課題3: OpenTelemetryで分散トレーシング

### 目的
マイクロサービス間のリクエストフローを追跡する。

### タスク

**Step 1: OpenTelemetry設定**
```javascript
const { NodeTracerProvider } = require('@opentelemetry/sdk-trace-node');
const { JaegerExporter } = require('@opentelemetry/exporter-jaeger');

const provider = new NodeTracerProvider();
provider.addSpanProcessor(
  new SimpleSpanProcessor(new JaegerExporter())
);
provider.register();
```

**Step 2: Span作成**
```javascript
const { trace } = require('@opentelemetry/api');

app.get('/api/user/:id', async (req, res) => {
  const tracer = trace.getTracer('user-service');
  const span = tracer.startSpan('get_user');

  const dbSpan = tracer.startSpan('db_query', { parent: span });
  const user = await db.query('SELECT * FROM users WHERE id = ?', req.params.id);
  dbSpan.end();

  span.end();
  res.json(user);
});
```

**Step 3: Jaegerで確認**
- http://localhost:16686

---

## 成果物
```
hands_on_results/
├── task1_structured_logging_report.md
├── task2_prometheus_report.md
└── task3_tracing_report.md
```

**評価ポイント**
- 定量的なデータ（レイテンシ、エラー率）
- ボトルネックの特定
- 実務での判断基準
