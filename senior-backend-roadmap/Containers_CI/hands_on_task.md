# Containers & CI/CD - 実践課題

## 課題1: Multi-stage Buildでイメージサイズを削減する

### 目的
Single-stageとMulti-stageのイメージサイズを比較し、最適化効果を体験する。

### タスク

**Step 1: Single-stage Dockerfile**
```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["node", "dist/server.js"]
```

```bash
docker build -t myapp:single .
docker images myapp:single
# サイズを記録
```

**Step 2: Multi-stage Dockerfile**
```dockerfile
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

```bash
docker build -t myapp:multi .
docker images myapp:multi
# サイズを記録
```

### 実験レポート
```markdown
| ビルド方式 | イメージサイズ | 削減率 |
|----------|------------|-------|
| Single-stage | MB | - |
| Multi-stage | MB | % |
```

---

## 課題2: Graceful Shutdownを実装する

### 目的
処理中のリクエストを終了させてからコンテナを停止する。

### タスク

**Step 1: Graceful Shutdown実装**
```javascript
const express = require('express');
const app = express();

app.get('/slow', (req, res) => {
  setTimeout(() => res.json({ message: 'Done' }), 5000);
});

const server = app.listen(3000);

process.on('SIGTERM', () => {
  console.log('SIGTERM received');
  server.close(() => {
    console.log('Server closed');
    process.exit(0);
  });

  setTimeout(() => {
    console.error('Forcefully shutting down');
    process.exit(1);
  }, 30000);
});
```

**Step 2: テスト**
```bash
docker run -d --name myapp -p 3000:3000 myapp
curl http://localhost:3000/slow &
sleep 1
docker stop myapp
# ログを確認: "Server closed"が表示されるか
```

---

## 課題3: CI/CDパイプラインを構築する

### 目的
GitHub Actionsで自動テスト・ビルド・デプロイを実装する。

### タスク

**`.github/workflows/ci.yml`**
```yaml
name: CI/CD
on:
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm test
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: docker build -t myapp .
```

---

## 成果物
```
hands_on_results/
├── task1_multistage_report.md
├── task2_graceful_shutdown_report.md
└── task3_cicd_report.md
```
