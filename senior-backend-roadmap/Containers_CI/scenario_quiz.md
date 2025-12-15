# Containers & CI/CD - ケーススタディ

## シナリオ1: Dockerイメージが1.5GBで遅い
ビルドに10分、デプロイに5分かかり、開発速度が低下しています。

**Dockerfile**:
```dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
CMD ["node", "dist/server.js"]
```

**問題**: イメージサイズ1.5GB、`node_modules`（開発依存含む）が残る

### 設問
1. イメージが肥大化する原因を3つ挙げてください。
2. Multi-stage Buildで最適化してください。
3. さらに`.dockerignore`を使って改善してください。

---

## シナリオ2: Graceful Shutdown未実装でエラー多発
デプロイ時に「接続がリセットされました」エラーが多発しています。

**現状**: `docker stop`でSIGTERM → 10秒後にSIGKILL
**問題**: 処理中のリクエストが強制終了

### 設問
1. なぜエラーが発生するのか説明してください。
2. Graceful Shutdownを実装してください（Node.js/Go）。
3. Kubernetesの`terminationGracePeriodSeconds`はいくつに設定すべきですか？

---

## シナリオ3: ヘルスチェック未実装で503エラー
ローリングデプロイ時、新しいPodが起動直後に503エラーを返しています。

**問題**: DB接続完了前にトラフィックが流れる

### 設問
1. Liveness ProbeとReadiness Probeの違いを説明してください。
2. Readiness Probeを実装してください。
3. `initialDelaySeconds`はいくつに設定すべきですか？

---

## シナリオ4: CI/CDパイプラインが30分かかる
GitHub Actionsのパイプラインが遅く、デプロイまで30分かかっています。

**原因**:
- `npm install`が毎回5分
- テストが並列化されていない

### 設問
1. `npm install`を高速化する方法を3つ挙げてください。
2. テストを並列化してください。
3. キャッシュ戦略を設計してください。

---

## 解答のヒント
各シナリオでは、定量的な効果（イメージサイズ削減、デプロイ時間短縮）を示してください。
