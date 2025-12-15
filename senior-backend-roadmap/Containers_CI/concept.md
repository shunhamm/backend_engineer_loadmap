# Containers & CI/CD

## なぜ重要か
コンテナとCI/CDは、モダンな開発フローの基盤。Dockerの誤用で本番イメージが1GB超え、Graceful Shutdownなしで接続が切断、CI/CDパイプラインが遅くてデプロイに30分など、運用で致命的な問題を引き起こす。

---

## 1. Docker Multi-stage Build

### なぜ重要か
単純な`docker build`では、ビルドツール（npm, go build）やソースコードがイメージに残り、サイズが肥大化する。セキュリティリスクも高まる。

### 悪い例（Single-stage Build）

```dockerfile
FROM node:18
WORKDIR /app

# 依存関係インストール
COPY package*.json ./
RUN npm install

# アプリコピー
COPY . .

# ビルド
RUN npm run build

# 起動
CMD ["node", "dist/server.js"]
```

**問題点**:
- イメージサイズ: 1.2GB
- `node_modules`（開発依存含む）が含まれる
- ソースコード（`.ts`ファイル）が残る

### Multi-stage Build

```dockerfile
# Stage 1: Builder
FROM node:18 AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app

# 本番依存のみコピー
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY package*.json ./

USER node
CMD ["node", "dist/server.js"]
```

**改善点**:
- イメージサイズ: 150MB（1/8に削減）
- ソースコードなし
- 開発依存なし
- セキュリティ向上（node:18-alpine、非rootユーザー）

### Goの例

```dockerfile
# Stage 1: Builder
FROM golang:1.21 AS builder
WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o server .

# Stage 2: Production
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/

COPY --from=builder /app/server .

CMD ["./server"]
```

**改善点**:
- イメージサイズ: 10MB（golang:1.21は1GB）
- 静的バイナリのみ

### トレードオフ

| 方式 | イメージサイズ | ビルド時間 | セキュリティ | 推奨 |
|------|------------|----------|----------|------|
| Single-stage | 大きい（1GB〜） | 速い | 低い | × |
| Multi-stage | 小さい（100MB〜） | 少し遅い | 高い | ○ |
| Scratch（Goのみ） | 最小（10MB〜） | 速い | 最高 | ○ |

---

## 2. Graceful Shutdown（優雅な終了）

### なぜ重要か
Dockerコンテナ停止時、処理中のリクエストを強制終了すると、ユーザーにエラーが返る。データベーストランザクションが中断される。

### 問題のあるコード

```javascript
// 悪い例
const express = require('express');
const app = express();

app.get('/slow', (req, res) => {
  setTimeout(() => {
    res.json({ message: 'Done' });
  }, 5000);  // 5秒かかる処理
});

app.listen(3000);
```

**問題**:
- `docker stop` → SIGTERM → 10秒後にSIGKILL
- 処理中のリクエストが5秒残っていても、10秒後に強制終了
- クライアントはエラーを受け取る

### Graceful Shutdown実装

```javascript
// 良い例
const express = require('express');
const app = express();

app.get('/slow', (req, res) => {
  setTimeout(() => {
    res.json({ message: 'Done' });
  }, 5000);
});

const server = app.listen(3000);

// SIGTERM受信時
process.on('SIGTERM', () => {
  console.log('SIGTERM received, closing server...');

  // 新しいリクエストを拒否
  server.close(() => {
    console.log('Server closed');
    process.exit(0);
  });

  // 30秒経っても終了しない場合、強制終了
  setTimeout(() => {
    console.error('Forcefully shutting down');
    process.exit(1);
  }, 30000);
});
```

### Goの例

```go
package main

import (
    "context"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    server := &http.Server{Addr: ":8080"}

    // Graceful Shutdown
    go func() {
        sigint := make(chan os.Signal, 1)
        signal.Notify(sigint, os.Interrupt, syscall.SIGTERM)
        <-sigint

        ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
        defer cancel()

        if err := server.Shutdown(ctx); err != nil {
            log.Fatal("Server forced to shutdown:", err)
        }
    }()

    server.ListenAndServe()
}
```

### トレードオフ

| 設定 | 安全性 | デプロイ速度 | 適用シーン |
|------|-------|-----------|----------|
| Graceful Shutdown（30秒） | 高い | 遅い | 本番環境 |
| 即座にKILL | 低い | 速い | 開発環境 |

---

## 3. ヘルスチェック

### なぜ重要か
アプリが起動しても、DBコネクション確立前にトラフィックを流すと、エラーになる。適切なヘルスチェックで、準備完了後にトラフィックを流す。

### ヘルスチェックの種類

#### Liveness Probe（生存確認）
- コンテナが生きているか
- 失敗 → コンテナを再起動

```yaml
# kubernetes
livenessProbe:
  httpGet:
    path: /health/liveness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
```

#### Readiness Probe（準備完了確認）
- トラフィックを受け入れる準備ができているか
- 失敗 → トラフィックを流さない

```yaml
readinessProbe:
  httpGet:
    path: /health/readiness
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

### 実装例

```javascript
// Node.js
let isReady = false;

// 起動時にDB接続
db.connect().then(() => {
  isReady = true;
});

app.get('/health/liveness', (req, res) => {
  // 単純にレスポンス
  res.status(200).json({ status: 'alive' });
});

app.get('/health/readiness', (req, res) => {
  if (isReady) {
    res.status(200).json({ status: 'ready' });
  } else {
    res.status(503).json({ status: 'not ready' });
  }
});
```

---

## 4. CI/CDパイプライン

### なぜ重要か
手動デプロイは、ヒューマンエラーとデプロイ遅延の原因。CI/CDで自動化し、高速で安全なデプロイを実現。

### CI/CDの構成要素

1. **CI（Continuous Integration）**
   - コミットごとにテスト実行
   - ビルド成功を確認

2. **CD（Continuous Deployment）**
   - mainブランチへのマージで自動デプロイ
   - ステージング環境 → 本番環境

### GitHub Actionsの例

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Run linter
        run: npm run lint

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3

      - name: Build Docker image
        run: docker build -t myapp:${{ github.sha }} .

      - name: Push to registry
        run: docker push myapp:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: kubectl set image deployment/myapp myapp=myapp:${{ github.sha }}
```

### トレードオフ

| パイプライン | 安全性 | デプロイ速度 | 適用シーン |
|------------|-------|-----------|----------|
| 手動デプロイ | 低い | 遅い | × |
| CI（テストのみ） | 普通 | - | 開発初期 |
| CI/CD（自動デプロイ） | 高い | 速い | 本番環境 |

---

## 5. ブルーグリーンデプロイ

### なぜ重要か
ダウンタイムなしでデプロイできる。問題があればすぐにロールバック。

### 動作

```
[Blue Environment (現行)] ← トラフィック100%
[Green Environment (新版)] ← デプロイ完了、トラフィック0%

→ ヘルスチェック成功

[Blue Environment (現行)] ← トラフィック0%
[Green Environment (新版)] ← トラフィック100%

→ 問題発生

[Blue Environment (現行)] ← トラフィック100%（瞬時にロールバック）
[Green Environment (新版)] ← トラフィック0%
```

---

## まとめ: 判断のポイント

1. **Multi-stage Buildは必須**
   - イメージサイズ削減、セキュリティ向上

2. **Graceful Shutdownは本番必須**
   - 30秒のタイムアウト設定

3. **Readiness Probeで準備完了を確認**
   - DB接続、キャッシュ接続完了後にトラフィック

4. **CI/CDで自動化**
   - mainマージで自動デプロイ

5. **ブルーグリーンで瞬時ロールバック**
   - ダウンタイムなしデプロイ
