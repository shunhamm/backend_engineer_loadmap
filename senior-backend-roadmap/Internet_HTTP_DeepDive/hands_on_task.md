# Internet & HTTP Deep Dive - 実践課題

**学習目標**: DNS、TLS、HTTP/2の理論を実装で体験し、本番トラブルを解決できる技術力を身につける

**重要**: この課題は**Fail-First（失敗優先）**アプローチです。
1. まず問題を再現（バグを体験）
2. 次に修正（正しい実装を学ぶ）
3. 最後に分析（なぜそうなるか理解）

---

## Section 0: コードレビュー課題（モバイルで読みやすい）

**目的**: 通勤中やスキマ時間にコードの問題点を見抜く力を養成

以下の3つのコードスニペットを読み、問題点を特定してください。

---

### Quiz 1: DNS TTL設定

<details>
<summary>📱 コードを表示（クリックで展開）</summary>

```python
# Route 53でフェイルオーバー設定
import boto3

client = boto3.client('route53')

# Primary Record
response = client.change_resource_record_sets(
    HostedZoneId='Z123456',
    ChangeBatch={
        'Changes': [{
            'Action': 'UPSERT',
            'ResourceRecordSet': {
                'Name': 'api.example.com',
                'Type': 'A',
                'TTL': 3600,  # 1時間
                'ResourceRecords': [
                    {'Value': '52.1.2.3'}  # Tokyo ALB
                ]
            }
        }]
    }
)

# フェイルオーバー時は手動でTTLを60秒に変更
# → 障害発生後、スクリプトで変更予定
```

</details>

**Question**: このDNS設定で、障害発生時に何が問題になりますか？

<details>
<summary>💡 ヒント</summary>

- TTL 3600秒の意味は？
- 障害発生後にTTLを変更しても、すでにキャッシュされているユーザーには反映されるか？

</details>

<details>
<summary>✅ 解答と解説</summary>

**問題点**:

1. **障害発生後にTTLを変更しても手遅れ**
   - TTL 3600秒 → 障害発生前にアクセスしたユーザーは最大1時間古いIPをキャッシュ
   - 障害発生後にTTL 60秒に変更しても、既存のキャッシュには影響しない
   - **結果**: 最大1時間ユーザーがアクセスできない

2. **手動変更は遅すぎる**
   - 障害発生 → 検知 → 手動でスクリプト実行 → DNS反映（数分）
   - この間もユーザーは障害サーバーにアクセスし続ける

**正しい設計**:

```python
# Route 53 Health Checkと自動フェイルオーバー
response = client.change_resource_record_sets(
    HostedZoneId='Z123456',
    ChangeBatch={
        'Changes': [{
            'Action': 'UPSERT',
            'ResourceRecordSet': {
                'Name': 'api.example.com',
                'Type': 'A',
                'TTL': 60,  # 平常時から短く設定
                'SetIdentifier': 'Tokyo',
                'Failover': 'PRIMARY',
                'HealthCheckId': 'abc123',  # Health Check自動監視
                'ResourceRecords': [
                    {'Value': '52.1.2.3'}
                ]
            }
        }, {
            'Action': 'UPSERT',
            'ResourceRecordSet': {
                'Name': 'api.example.com',
                'Type': 'A',
                'TTL': 60,
                'SetIdentifier': 'Virginia',
                'Failover': 'SECONDARY',
                'ResourceRecords': [
                    {'Value': '54.10.20.30'}
                ]
            }
        }]
    }
)
```

**トレードオフ**:
- TTL 60秒 → DNS問い合わせ増加（コスト増、レイテンシ微増）
- しかし、障害時のフェイルオーバーが1分以内に完了
- **推奨**: 平常時TTL 300秒、切り替え予定24時間前にTTL 60秒に短縮

</details>

---

### Quiz 2: Keep-Alive設定ミス

<details>
<summary>📱 コードを表示（クリックで展開）</summary>

```javascript
// Express.js API Server
const express = require('express');
const app = express();

app.get('/api/users', async (req, res) => {
  const users = await db.query('SELECT * FROM users');
  res.json(users);
});

// サーバー起動
const server = app.listen(3000, () => {
  console.log('Server running on port 3000');
});

// Keep-Alive設定
server.keepAliveTimeout = 65000;  // 65秒
server.headersTimeout = 60000;    // 60秒
```

</details>

**Question**: この設定で、本番環境でどんな問題が発生しますか？

<details>
<summary>💡 ヒント</summary>

- `keepAliveTimeout`と`headersTimeout`の関係は？
- どちらが先にタイムアウトすべきか？

</details>

<details>
<summary>✅ 解答と解説</summary>

**問題点**:

**`headersTimeout`が`keepAliveTimeout`より短い**

```
keepAliveTimeout: 65秒  ← サーバーが接続を維持する時間
headersTimeout: 60秒    ← リクエストヘッダーを待つ時間
```

**何が起こるか**:

1. クライアントがKeep-Alive接続を再利用しようとする
2. サーバーはまだ接続を維持している（65秒以内）
3. しかし、`headersTimeout`が60秒で発火
4. **502 Bad Gateway**エラーが発生

**正しい設定**:

```javascript
server.keepAliveTimeout = 65000;  // 65秒
server.headersTimeout = 66000;    // 66秒（keepAliveTimeoutより長く）
```

**理由**:
- `headersTimeout`は`keepAliveTimeout`より長く設定すべき
- これにより、Keep-Alive接続がタイムアウトする前にリクエストが確実に処理される

**Node.js公式ドキュメントの推奨**:
> headersTimeout should be set to a value greater than keepAliveTimeout to prevent connections from being closed prematurely

**ALB/ELBとの組み合わせ**:

```javascript
// ALB Idle Timeout: 60秒（デフォルト）
// Node.js設定
server.keepAliveTimeout = 65000;  // ALBより長く
server.headersTimeout = 66000;    // keepAliveTimeoutより長く
```

**トレードオフ**:
- タイムアウトが長いほど、接続プール枯渇のリスク増加
- しかし、短すぎると頻繁に再接続（TLS Handshakeオーバーヘッド）
- **推奨**: ALB Idle Timeout + 5秒

</details>

---

### Quiz 3: HTTP/2のアンチパターン

<details>
<summary>📱 コードを表示（クリックで展開）</summary>

```javascript
// フロントエンド（React）
// 画像を複数ドメインに分散配信（Domain Sharding）

const imageDomains = [
  'https://cdn1.example.com',
  'https://cdn2.example.com',
  'https://cdn3.example.com',
  'https://cdn4.example.com',
];

function ImageGallery({ images }) {
  return (
    <div>
      {images.map((image, index) => {
        // ドメインをラウンドロビンで選択
        const domain = imageDomains[index % 4];
        return <img key={index} src={`${domain}/${image}`} />;
      })}
    </div>
  );
}

// nginx.conf（各CDNサーバー）
server {
  listen 443 ssl http2;
  server_name cdn1.example.com;
  # ... 省略
}
```

</details>

**Question**: HTTP/2を有効化しているのに、パフォーマンスが改善しない理由は？

<details>
<summary>💡 ヒント</summary>

- Domain Shardingは何のために使うテクニック？
- HTTP/2のMultiplexingとの相性は？

</details>

<details>
<summary>✅ 解答と解説</summary>

**問題点**:

**Domain ShardingはHTTP/1.1時代のテクニック**

**HTTP/1.1の問題**:
- 1ドメインあたり6並行接続まで
- 100個の画像 → 17バッチに分割（100 ÷ 6 = 17）
- **Domain Sharding**: 4ドメインに分散 → 24並行接続（6 × 4）

**HTTP/2では逆効果**:

```
[HTTP/1.1]
cdn1.example.com: 6接続 → 25個の画像
cdn2.example.com: 6接続 → 25個の画像
cdn3.example.com: 6接続 → 25個の画像
cdn4.example.com: 6接続 → 25個の画像
---
合計: 24並行接続

[HTTP/2]
cdn1.example.com: 1接続 → 25個の画像（Multiplexing）
cdn2.example.com: 1接続 → 25個の画像
cdn3.example.com: 1接続 → 25個の画像
cdn4.example.com: 1接続 → 25個の画像
---
合計: 4接続 × 各TLS Handshake
```

**なぜ遅くなるか**:

1. **4ドメイン → 4回のDNS解決**（200ms × 4 = 800ms）
2. **4ドメイン → 4回のTLS Handshake**（100ms × 4 = 400ms）
3. **TCP Congestion Controlの非効率化**
   - 1接続で100個 → TCP Window Scalingで高速化
   - 4接続で25個ずつ → 各接続がSlow Start

**正しい設計**:

```javascript
// HTTP/2では単一ドメインに集約
const CDN_DOMAIN = 'https://cdn.example.com';

function ImageGallery({ images }) {
  return (
    <div>
      {images.map((image, index) => (
        <img key={index} src={`${CDN_DOMAIN}/${image}`} />
      ))}
    </div>
  );
}
```

**効果**:
- DNS解決: 1回のみ
- TLS Handshake: 1回のみ
- Multiplexing: 1接続で100並行リクエスト

**実測例**:

| 方式 | DNS | TLS | ダウンロード | 合計 |
|------|-----|-----|-------------|------|
| Domain Sharding（4ドメイン） | 800ms | 400ms | 500ms | 1700ms |
| 単一ドメイン（HTTP/2） | 200ms | 100ms | 500ms | 800ms |

**削減**: 1700ms → 800ms（53%改善）

</details>

---

## Section 1: DNS TTLとフェイルオーバーの体験（Fail-First）

### 学習目標

- DNS TTLがフェイルオーバー速度に与える影響を体験
- Route 53 Health Checkの動作を理解
- 本番障害時の判断基準を身につける

---

### Phase 1: 問題を再現（TTL 3600秒でフェイルオーバー失敗）

#### 環境構築

<details>
<summary>📋 Docker Composeで2サーバー構成（クリックで展開）</summary>

```yaml
# docker-compose.yml
version: '3'
services:
  server1:
    image: nginx:alpine
    ports:
      - "8001:80"
    volumes:
      - ./server1.html:/usr/share/nginx/html/index.html

  server2:
    image: nginx:alpine
    ports:
      - "8002:80"
    volumes:
      - ./server2.html:/usr/share/nginx/html/index.html
```

```html
<!-- server1.html -->
<h1>Server 1 (Tokyo)</h1>

<!-- server2.html -->
<h1>Server 2 (Virginia)</h1>
```

```bash
docker-compose up -d
```

</details>

#### Step 1: TTL 3600秒のDNS設定をシミュレート

```bash
# /etc/hostsでDNSをシミュレート
echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts

# 確認
curl http://myapp.local:8001
# → "Server 1 (Tokyo)" が表示される
```

#### Step 2: 「障害発生」をシミュレート

```bash
# Server 1を停止（障害発生）
docker-compose stop server1

# ユーザー視点でアクセス
curl http://myapp.local:8001
# → エラー（Connection refused）
```

#### Step 3: DNS変更（Server 2にフェイルオーバー）

```bash
# /etc/hostsを編集（Server 2に切り替え）
sudo sed -i '' 's/127.0.0.1/127.0.0.2/' /etc/hosts
# ※ Linuxの場合: sudo sed -i 's/127.0.0.1/127.0.0.2/' /etc/hosts

# 再度アクセス
curl http://myapp.local:8002
# → "Server 2 (Virginia)" が表示される
```

#### Step 4: **問題発生** - ブラウザではまだServer 1にアクセスしてしまう

```bash
# ブラウザのDNSキャッシュをシミュレート
# → 実際のブラウザでは、TTL 3600秒の間は古いIPをキャッシュし続ける

# macOSのDNSキャッシュを確認
dscacheutil -cachedump -entries Host | grep myapp.local

# Chromeブラウザで chrome://net-internals/#dns を開く
# → myapp.localのキャッシュが残っている
```

**体験すべきこと**:
- `/etc/hosts`を変更しても、ブラウザのDNSキャッシュは即座に更新されない
- `dscacheutil -flushcache`でキャッシュをクリアしても、ブラウザは独自キャッシュを持つ
- **実際の障害時、ユーザーは最大1時間アクセスできない**

---

### Phase 2: 修正（TTL 60秒 + Health Check自動フェイルオーバー）

#### Step 1: dnsmasqで動的TTL設定

<details>
<summary>📋 dnsmasqのセットアップ（クリックで展開）</summary>

```bash
# macOS
brew install dnsmasq

# 設定ファイル作成
cat > /usr/local/etc/dnsmasq.conf <<EOF
# DNSキャッシュを無効化（TTLを尊重）
no-negcache

# カスタムDNS設定
address=/myapp.local/127.0.0.1

# TTL設定（60秒）
local-ttl=60
EOF

# dnsmasq起動
sudo brew services start dnsmasq

# macOSのDNS設定を変更
sudo mkdir -p /etc/resolver
echo "nameserver 127.0.0.1" | sudo tee /etc/resolver/myapp.local
```

</details>

#### Step 2: TTLが60秒で減少する様子を観察

```bash
# TTLをリアルタイム監視
watch -n 1 'dig @127.0.0.1 myapp.local | grep -A1 "ANSWER SECTION"'

# 出力例
# ;; ANSWER SECTION:
# myapp.local.    60    IN    A    127.0.0.1
#
# （1秒後）
# myapp.local.    59    IN    A    127.0.0.1
#
# （60秒後、キャッシュクリア）
# myapp.local.    60    IN    A    127.0.0.1
```

#### Step 3: フェイルオーバーをスクリプトで自動化

<details>
<parameter name="summary">📋 Health Checkスクリプト（クリックで展開）</summary>

```bash
#!/bin/bash
# health_check.sh

PRIMARY="127.0.0.1:8001"
SECONDARY="127.0.0.2:8002"
DNSMASQ_CONF="/usr/local/etc/dnsmasq.conf"

while true; do
  # Primary Health Check
  if curl -f -s http://$PRIMARY > /dev/null; then
    echo "Primary is healthy"
    sed -i '' 's/address=\/myapp.local\/.*/address=\/myapp.local\/127.0.0.1/' $DNSMASQ_CONF
  else
    echo "Primary is DOWN → Failover to Secondary"
    sed -i '' 's/address=\/myapp.local\/.*/address=\/myapp.local\/127.0.0.2/' $DNSMASQ_CONF
  fi

  # dnsmasq再起動
  sudo brew services restart dnsmasq

  sleep 10  # 10秒ごとにチェック
done
```

</details>

```bash
# スクリプト実行
chmod +x health_check.sh
./health_check.sh &

# Server 1を停止
docker-compose stop server1

# 10秒後、自動的にServer 2に切り替わる
dig @127.0.0.1 myapp.local
# → 127.0.0.2 に変更されている

# TTL 60秒なので、最悪70秒で全ユーザーが切り替わる
```

---

### Phase 3: 分析（なぜTTL 60秒が重要か）

#### 実験: TTL 3600秒 vs 60秒の比較

| 項目 | TTL 3600秒 | TTL 60秒 |
|------|-----------|----------|
| DNS問い合わせ頻度 | 1時間に1回 | 1分に1回 |
| フェイルオーバー完了時間 | 最大1時間 | 最大70秒 |
| Route 53コスト（100万リクエスト/日） | $0.40/日 | $24/日 |
| レイテンシ増加 | 0ms（キャッシュ） | +5ms（DNS解決） |

**計算例**:

```python
# 1日100万アクセスのサイト
daily_requests = 1_000_000

# TTL 3600秒の場合
dns_queries_3600 = daily_requests / (3600 / 60)  # 1時間=60分
# = 16,667クエリ/日
cost_3600 = (dns_queries_3600 / 1_000_000) * 0.40
# = $0.007/日

# TTL 60秒の場合
dns_queries_60 = daily_requests / (60 / 60)  # 1分=1分
# = 1,000,000クエリ/日
cost_60 = (dns_queries_60 / 1_000_000) * 0.40
# = $0.40/日

print(f"TTL 3600秒: ${cost_3600:.3f}/日")
print(f"TTL 60秒: ${cost_60:.3f}/日")
print(f"コスト増: ${cost_60 - cost_3600:.3f}/日 (57倍)")
```

**実務での判断**:

1. **平常時**: TTL 300秒（5分）
   - フェイルオーバー: 最大5分
   - DNS問い合わせ: 適度（コスト削減）

2. **切り替え予定時**: TTL 60秒
   - メンテナンス24時間前にTTL短縮
   - フェイルオーバー: 最大1分

3. **超高可用性システム**: TTL 30秒
   - 金融系、医療系
   - コストよりダウンタイム削減を優先

#### レポート作成

```markdown
## DNS TTL実験レポート

### 実験1: TTL 3600秒でのフェイルオーバー
- Server 1停止後、ブラウザアクセス結果:
- DNSキャッシュクリアまでの時間:
- 実測フェイルオーバー時間:

### 実験2: TTL 60秒でのフェイルオーバー
- Server 1停止後、ブラウザアクセス結果:
- 自動フェイルオーバー完了時間:
- Route 53コスト試算:

### 実務での判断基準
- どのようなシステムでTTL 60秒を採用すべきか:
- TTL短縮のトレードオフ:
```

---

## Section 2: Keep-AliveとTLS Handshakeの計測（Fail-First）

### 学習目標

- Keep-Alive無効時のTLS Handshakeオーバーヘッドを体験
- 10リクエストで3秒かかる原因を定量的に分析
- 実務でのKeep-Alive設定基準を理解

---

### Phase 1: 問題を再現（Keep-Alive無効で3秒）

#### 環境構築

<details>
<summary>📋 Node.js HTTPSサーバー（クリックで展開）</summary>

```javascript
// server.js
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('server-key.pem'),
  cert: fs.readFileSync('server-cert.pem')
};

const server = https.createServer(options, (req, res) => {
  res.writeHead(200);
  res.end('Hello Secure World\n');
});

// Keep-Aliveを意図的に無効化
server.keepAliveTimeout = 0;  // 即座に切断

server.listen(8443, () => {
  console.log('HTTPS Server running on https://localhost:8443');
});
```

```bash
# 自己署名証明書生成
openssl req -nodes -new -x509 \
  -keyout server-key.pem \
  -out server-cert.pem \
  -days 365 \
  -subj "/C=JP/ST=Tokyo/L=Tokyo/O=Test/CN=localhost"

# サーバー起動
node server.js
```

</details>

#### Step 1: 10リクエストで3秒かかることを体験

```python
# benchmark_no_keepalive.py
import requests
import time
import urllib3

urllib3.disable_warnings()  # 自己署名証明書の警告を抑制

url = 'https://localhost:8443'
times = []

start_total = time.time()

for i in range(10):
    session = requests.Session()  # 毎回新規セッション
    session.verify = False

    start = time.time()
    response = session.get(url)
    elapsed = time.time() - start

    times.append(elapsed)
    print(f"Request {i+1}: {elapsed*1000:.2f} ms")
    session.close()

total_time = time.time() - start_total
avg_time = sum(times) / len(times)

print(f"\nTotal time: {total_time:.2f} s")
print(f"Average time per request: {avg_time*1000:.2f} ms")
```

```bash
python3 benchmark_no_keepalive.py

# 出力例
# Request 1: 152.34 ms
# Request 2: 145.67 ms
# Request 3: 148.92 ms
# ...
# Total time: 1.48 s
# Average time per request: 148.12 ms
```

**体験すべきこと**:
- 各リクエストが100〜150ms（TLS Handshake含む）
- 10リクエストで約1.5秒（Keep-Alive無効）
- ローカル環境でもこの遅延 → 本番環境（RTT 50ms）では3秒以上

#### Step 2: Wiresharkでパケットキャプチャ

```bash
# Wiresharkでキャプチャ開始
# Interface: Loopback (lo0)
# Filter: tcp.port == 8443

# 再度ベンチマーク実行
python3 benchmark_no_keepalive.py
```

**観察ポイント**:

```
[Request 1]
1. TCP SYN → SYN-ACK → ACK (3-way handshake)
2. TLS ClientHello
3. TLS ServerHello, Certificate, ServerKeyExchange
4. TLS ClientKeyExchange, ChangeCipherSpec, Finished
5. TLS ChangeCipherSpec, Finished
6. HTTP GET /
7. HTTP 200 OK
8. TCP FIN → FIN-ACK → ACK (接続切断)

[Request 2]
→ 同じ流れを繰り返す（Keep-Alive無効のため）
```

**パケット数**:
- 1リクエストあたり: 約15パケット
- 10リクエスト: 150パケット

---

### Phase 2: 修正（Keep-Alive有効化で1秒以下）

#### Step 1: Keep-Alive有効化

```javascript
// server_keepalive.js
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('server-key.pem'),
  cert: fs.readFileSync('server-cert.pem')
};

const server = https.createServer(options, (req, res) => {
  res.writeHead(200);
  res.end('Hello Secure World\n');
});

// Keep-Alive有効化
server.keepAliveTimeout = 65000;  // 65秒
server.headersTimeout = 66000;    // 66秒（keepAliveTimeoutより長く）

server.listen(8443, () => {
  console.log('HTTPS Server running on https://localhost:8443');
  console.log(`keepAliveTimeout: ${server.keepAliveTimeout}ms`);
  console.log(`headersTimeout: ${server.headersTimeout}ms`);
});
```

```bash
# サーバー再起動
pkill -f "node server"
node server_keepalive.js
```

#### Step 2: Keep-Alive有効で計測

```python
# benchmark_keepalive.py
import requests
import time
import urllib3

urllib3.disable_warnings()

url = 'https://localhost:8443'
times = []

# セッションを再利用
session = requests.Session()
session.verify = False

start_total = time.time()

for i in range(10):
    start = time.time()
    response = session.get(url)
    elapsed = time.time() - start

    times.append(elapsed)
    print(f"Request {i+1}: {elapsed*1000:.2f} ms")

total_time = time.time() - start_total
avg_time = sum(times) / len(times)

print(f"\nTotal time: {total_time:.2f} s")
print(f"Average time per request: {avg_time*1000:.2f} ms")
```

```bash
python3 benchmark_keepalive.py

# 出力例
# Request 1: 145.23 ms  ← 初回のみTLS Handshake
# Request 2: 8.12 ms    ← 2回目以降はHandshakeなし
# Request 3: 7.89 ms
# ...
# Total time: 0.22 s
# Average time per request: 21.34 ms
```

**改善効果**:
- 総時間: 1.48s → 0.22s（**85%削減**）
- 2回目以降: 145ms → 8ms（**95%削減**）

---

### Phase 3: 分析（TLS Handshakeの内訳）

#### Wiresharkで比較

**Keep-Alive無効（10リクエスト）**:
```
Total packets: 150
TLS Handshakes: 10回
TCP Connections: 10回
```

**Keep-Alive有効（10リクエスト）**:
```
Total packets: 25
TLS Handshakes: 1回
TCP Connections: 1回
```

**削減率**: 150パケット → 25パケット（**83%削減**）

#### TLS Handshake内訳の詳細分析

```python
# analyze_handshake.py
import subprocess
import json

# curlの詳細タイミング出力
result = subprocess.run([
    'curl', '-w', '@curl-format.txt', '-o', '/dev/null', '-s', '-k',
    'https://localhost:8443'
], capture_output=True, text=True)

# curl-format.txt
"""
time_namelookup:  %{time_namelookup}s\n
time_connect:     %{time_connect}s\n
time_appconnect:  %{time_appconnect}s\n
time_pretransfer: %{time_pretransfer}s\n
time_starttransfer: %{time_starttransfer}s\n
time_total:       %{time_total}s\n
"""

# 出力例（Keep-Alive無効）
# time_namelookup:  0.001s
# time_connect:     0.002s  ← TCP handshake
# time_appconnect:  0.125s  ← TLS handshake完了
# time_pretransfer: 0.125s
# time_starttransfer: 0.127s
# time_total:       0.127s

# 内訳
# DNS: 1ms
# TCP: 1ms (0.002 - 0.001)
# TLS: 123ms (0.125 - 0.002)  ← ボトルネック
# HTTP: 2ms (0.127 - 0.125)
```

**TLS Handshake 123msの内訳**:

| ステップ | 往復回数 | 時間 |
|---------|---------|------|
| TCP 3-way handshake | 1-RTT | 1ms（ローカル） |
| TLS ClientHello → ServerHello | 1-RTT | 50ms |
| Certificate Verify | 0 | 20ms（CPU処理） |
| Key Exchange | 1-RTT | 50ms |
| **合計** | **2-RTT** | **121ms** |

**RTT=50msの本番環境**:
- TLS Handshake: 2-RTT × 50ms = 100ms
- 10リクエスト: 100ms × 10 = 1000ms = **1秒**

#### レポート作成

```markdown
## TLS Handshake実験レポート

### 計測結果
| 設定 | 総時間 | 平均レスポンスタイム | TLS Handshake発生回数 | パケット数 |
|-----|-------|-----------------|-------------------|----------|
| Keep-Alive無効 |  |  |  |  |
| Keep-Alive有効 |  |  |  |  |

### Wiresharkキャプチャ分析
- TLS Handshakeのステップ数:
- 各ステップの所要時間:
- Keep-Alive無効時の総パケット数:
- Keep-Alive有効時の総パケット数:

### 実務への示唆
- API Gatewayでの推奨Keep-Alive設定:
- モバイルアプリでの注意点（接続プール管理）:
- TLS 1.3への移行効果（2-RTT → 1-RTT）:
```

---

## Section 3: HTTP/2 MultiplexingとHead-of-Line Blocking（Fail-First）

### 学習目標

- HTTP/1.1の6並行接続制限を体験
- HTTP/2のMultiplexingで並行化
- TCP Head-of-Line Blockingの限界を理解

---

### Phase 1: 問題を再現（HTTP/1.1で2バッチ化）

#### 環境構築

<details>
<summary>📋 Nginxで遅延エンドポイント（クリックで展開）</summary>

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    server {
        listen 8080;
        server_name localhost;

        # 即座にレスポンス
        location / {
            return 200 "Fast response\n";
            add_header Content-Type text/plain;
        }

        # 1秒遅延
        location /slow {
            echo_sleep 1.0;
            echo "Slow response after 1s";
        }
    }
}
```

```bash
# Docker起動（nginx-extrasでecho_sleep使用）
docker run -d --name nginx-slow \
  -p 8080:8080 \
  -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf \
  openresty/openresty:alpine

# 動作確認
time curl http://localhost:8080/slow
# → 約1秒後に "Slow response after 1s"
```

</details>

#### Step 1: HTTP/1.1で10リクエスト並行実行

```bash
# 10リクエストを同時に投げる
time (
  for i in {1..10}; do
    curl http://localhost:8080/slow &
  done
  wait
)

# 出力例
# Slow response after 1s
# ...（10行）
# real    0m2.015s  ← 約2秒（2バッチ）
# user    0m0.015s
# sys     0m0.020s
```

**何が起こっているか**:

```
[ブラウザの並行接続制限]
Batch 1（6リクエスト）: 1秒
Batch 2（4リクエスト）: 1秒
---
合計: 2秒
```

#### Step 2: Chrome DevToolsで視覚的に確認

<details>
<summary>📋 テスト用HTML（クリックで展開）</summary>

```html
<!-- test_http1.html -->
<!DOCTYPE html>
<html>
<head>
  <title>HTTP/1.1 Test</title>
</head>
<body>
  <h1>HTTP/1.1 Parallel Requests</h1>
  <button onclick="testHTTP1()">Test 10 Requests</button>
  <div id="result"></div>

  <script>
    async function testHTTP1() {
      const startTime = Date.now();
      const promises = [];

      for (let i = 0; i < 10; i++) {
        promises.push(
          fetch('http://localhost:8080/slow')
            .then(r => r.text())
        );
      }

      await Promise.all(promises);
      const elapsed = Date.now() - startTime;

      document.getElementById('result').innerText =
        `Completed in ${elapsed}ms`;
    }
  </script>
</body>
</html>
```

</details>

```bash
# ローカルサーバー起動
python3 -m http.server 3000

# ブラウザで開く
open http://localhost:3000/test_http1.html
```

**Chrome DevTools観察**:
1. F12 → Network Tab
2. "Test 10 Requests"ボタンをクリック
3. **Waterfall**を確認

```
[Waterfall]
Request 1-6: 並行実行（Stalled期間なし）
Request 7-10: Stalled（待機）→ 6個完了後に開始
```

**Stalled時間**: 約1秒（Batch 1完了待ち）

---

### Phase 2: 修正（HTTP/2でMultiplexing）

#### Step 1: NginxでHTTP/2有効化

```nginx
# nginx_http2.conf
events {
    worker_connections 1024;
}

http {
    server {
        listen 8443 ssl http2;
        server_name localhost;

        ssl_certificate /etc/nginx/server-cert.pem;
        ssl_certificate_key /etc/nginx/server-key.pem;

        location / {
            return 200 "Fast response\n";
            add_header Content-Type text/plain;
        }

        location /slow {
            echo_sleep 1.0;
            echo "Slow response after 1s (HTTP/2)";
        }
    }
}
```

```bash
# Docker起動
docker run -d --name nginx-http2 \
  -p 8443:8443 \
  -v $(pwd)/nginx_http2.conf:/etc/nginx/nginx.conf \
  -v $(pwd)/server-cert.pem:/etc/nginx/server-cert.pem \
  -v $(pwd)/server-key.pem:/etc/nginx/server-key.pem \
  openresty/openresty:alpine

# 動作確認（HTTP/2）
time (
  for i in {1..10}; do
    curl -k --http2 https://localhost:8443/slow &
  done
  wait
)

# 出力例
# real    0m1.023s  ← 約1秒（1バッチ）
```

**改善効果**: 2秒 → 1秒（**50%削減**）

#### Step 2: Chrome DevToolsで確認

```html
<!-- test_http2.html -->
<!DOCTYPE html>
<html>
<head>
  <title>HTTP/2 Test</title>
</head>
<body>
  <h1>HTTP/2 Multiplexing Test</h1>
  <button onclick="testHTTP2()">Test 10 Requests</button>
  <div id="result"></div>

  <script>
    async function testHTTP2() {
      const startTime = Date.now();
      const promises = [];

      for (let i = 0; i < 10; i++) {
        promises.push(
          fetch('https://localhost:8443/slow')
            .then(r => r.text())
        );
      }

      await Promise.all(promises);
      const elapsed = Date.now() - startTime;

      document.getElementById('result').innerText =
        `Completed in ${elapsed}ms (HTTP/2)`;
    }
  </script>
</body>
</html>
```

**Waterfall観察**:
```
[HTTP/2 Waterfall]
Request 1-10: すべて並行実行（Stalled時間なし）
Connection ID: すべて同じ（1接続で多重化）
```

---

### Phase 3: 分析（HTTP/2の限界 - TCP Head-of-Line Blocking）

#### 実験: パケットロス環境でのHTTP/2性能劣化

<details>
<summary>📋 tcコマンドでパケットロス5%をシミュレート（クリックで展開）</summary>

```bash
# Linuxのみ（macOSではdummynetを使用）
# Dockerコンテナ内でパケットロス設定

docker exec -it nginx-http2 sh

# パケットロス5%を設定
tc qdisc add dev eth0 root netem loss 5%

# 確認
tc qdisc show dev eth0
# → qdisc netem ... loss 5%
```

</details>

```bash
# パケットロスなし
time curl -k --http2 https://localhost:8443/slow
# → 1.0秒

# パケットロス5%
time curl -k --http2 https://localhost:8443/slow
# → 1.5秒〜3秒（再送で遅延）
```

**なぜ遅くなるか**:

**HTTP/2 over TCP**:
```
Stream 1: [Packet 1] [Packet 2] [Packet 3]
Stream 2: [Packet 4] [Packet 5] [Packet 6]
↓
TCPレイヤーでシリアライズ: [1] [2] [3] [4] [5] [6]
```

**Packet 3がロスト**:
```
TCPはPacket 3の再送を待つ
→ Packet 4, 5, 6もブロック（Stream 2も影響）
→ これがTCP Head-of-Line Blocking
```

**HTTP/3（QUIC）なら**:
```
Stream 1のPacket 3がロスト
→ Stream 1のみ再送、Stream 2は影響を受けない
```

#### 比較表

| プロトコル | 10リクエスト（パケットロスなし） | 10リクエスト（パケットロス5%） |
|-----------|-------------------------------|------------------------------|
| HTTP/1.1 | 2.0秒 | 2.2秒 |
| HTTP/2 | 1.0秒 | 2.5秒 |
| HTTP/3（参考） | 1.0秒 | 1.1秒 |

**示唆**:
- HTTP/2はパケットロス環境で性能劣化
- モバイル環境（LTE: 5%ロス）ではHTTP/3が有利

#### レポート作成

```markdown
## HTTP/2 Multiplexing実験レポート

### 計測結果
| プロトコル | 10リクエスト合計時間 | コネクション数 | Stalled時間 |
|----------|-------------------|------------|-----------|
| HTTP/1.1 |  |  |  |
| HTTP/2 |  |  |  |

### Chrome DevToolsの観察
- HTTP/1.1のConnection IDパターン:
- HTTP/2のConnection IDパターン:
- Stalledが発生したリクエスト:

### パケットロス環境での性能
- HTTP/1.1（パケットロス5%）:
- HTTP/2（パケットロス5%）:
- TCP Head-of-Line Blockingの影響:

### 実務への示唆
- HTTP/2が効果的なシーン:
- HTTP/2が不利なシーン:
- Domain Shardingを使うべきか:
```

---

## 発展課題

### 課題A: TLS 1.3の0-RTTでリプレイアタックを再現

<details>
<summary>📋 Goで0-RTT対応サーバー（クリックで展開）</summary>

```go
// server_0rtt.go
package main

import (
    "crypto/tls"
    "fmt"
    "net/http"
    "sync/atomic"
)

var counter int64

func main() {
    http.HandleFunc("/api/payment", func(w http.ResponseWriter, r *http.Request) {
        count := atomic.AddInt64(&counter, 1)
        fmt.Printf("Payment received #%d\n", count)
        w.Write([]byte(fmt.Sprintf("Payment #%d processed", count)))
    })

    config := &tls.Config{
        MinVersion: tls.VersionTLS13,
        MaxEarlyData: 1024,  // 0-RTT有効化
    }

    server := &http.Server{
        Addr:      ":8443",
        TLSConfig: config,
    }

    fmt.Println("Server running with TLS 1.3 0-RTT enabled")
    server.ListenAndServeTLS("server-cert.pem", "server-key.pem")
}
```

</details>

**タスク**:
1. サーバー起動し、2回同じリクエストを送信
2. サーバー側で`Payment #1`と`#2`が表示される（リプレイアタック成功）
3. Idempotency Keyを実装し、2回目が拒否されることを確認

---

### 課題B: Route 53でWeighted Routingを設定

**タスク**:
1. Route 53でWeighted Routingを設定
2. トラフィック比率を90:10に設定
3. 100リクエスト送信し、実際の比率を計測
4. Blue-Green Deploymentのシミュレーション

---

### 課題C: HTTP/3（QUIC）の性能比較

**タスク**:
1. Caddy Serverを使ってHTTP/3を有効化
2. パケットロス5%環境でHTTP/2とHTTP/3を比較
3. Connection Migrationの動作確認（Wi-Fi ↔ LTE切り替え）

---

## AI Code Reviewで学習を深める

コードを書き終えたら、以下のプロンプトでAIにコードレビューを依頼しましょう。

```
あなたはシニアバックエンドエンジニアのコードレビュアーです。

# レビュー対象
[あなたが書いたコードをここに貼る]

# レビュー観点
1. DNS TTL設定は適切か（フェイルオーバー速度とコストのバランス）
2. Keep-Alive設定でheadersTimeoutがkeepaliveTimeoutより長いか
3. HTTP/2使用時にDomain Shardingを使っていないか
4. TLS 1.3の0-RTTを非冪等なAPI（POST/PUT/DELETE）で有効にしていないか
5. パフォーマンス計測結果は定量的か（ms単位、パケット数）

# お願い
- 指摘は具体的に（「この行のこの部分」と明示）
- 修正案をコード付きで提示
- トレードオフを説明（「なぜこの設定にすべきか」）

レビューをお願いします。
```

---

## 成果物チェックリスト

以下のファイルを作成し、定量的なデータを記録してください。

```
hands_on_results/
├── section1_dns_ttl_report.md
│   ├── TTL 3600秒と60秒の比較表
│   ├── フェイルオーバー完了時間の実測値
│   └── Route 53コスト試算
├── section2_tls_keepalive_report.md
│   ├── Keep-Alive有無の比較表
│   ├── Wiresharkキャプチャ分析（パケット数）
│   └── TLS Handshake内訳（curlタイミング）
└── section3_http2_multiplexing_report.md
    ├── HTTP/1.1とHTTP/2の比較表
    ├── Chrome DevToolsのWaterfall分析
    └── パケットロス環境での性能比較
```

**評価ポイント**:
- [ ] 定量的なデータ（レスポンスタイム、パケット数）を記録
- [ ] 「なぜそうなるか」を技術的に説明
- [ ] トレードオフを明記（メリット・デメリット）
- [ ] 実務での判断基準を示す（「どんな時にTTL 60秒を使うべきか」等）
- [ ] Wireshark/Chrome DevToolsのキャプチャ画像を添付

---

## 次のステップ

hands_on_task.mdを完了したら、次のトピック（OS_Concurrency）に進んでください。

**学んだことを活かす**:
- 既存プロジェクトのDNS TTL設定を見直す
- API ServerのKeep-Alive設定を確認
- HTTP/2を有効化し、Domain Shardingを削除
- TLS 1.3の0-RTTをGETのみに制限
