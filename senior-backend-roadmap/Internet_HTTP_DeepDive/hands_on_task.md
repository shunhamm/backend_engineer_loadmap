# Internet & HTTP Deep Dive - 実践課題

## 課題1: DNSのTTLとキャッシュ動作を観察する

### 目的
DNSのTTL設定によって、フェイルオーバーの速度がどう変わるかを体験する。

### 環境構築

1. **Dockerで2つのWebサーバーを起動**

```bash
# server1（ポート8001）
docker run -d --name server1 -p 8001:80 nginx:alpine

# server2（ポート8002）
docker run -d --name server2 -p 8002:80 nginx:alpine

# それぞれのindex.htmlを識別可能にする
docker exec server1 sh -c "echo 'Server 1' > /usr/share/nginx/html/index.html"
docker exec server2 sh -c "echo 'Server 2' > /usr/share/nginx/html/index.html"
```

2. **/etc/hostsでローカルDNSをシミュレート**

```bash
# まずserver1を参照
echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts
```

### タスク

#### Step 1: TTL=300秒の動作を観察
1. `curl http://myapp.local:8001`を実行し、"Server 1"が返ることを確認
2. `/etc/hosts`を編集し、`127.0.0.1`を`127.0.0.2`に変更（server2を参照）
3. すぐに`curl http://myapp.local:8002`を実行
4. **何が起こるか観察し、DNSキャッシュの影響を記録**

#### Step 2: DNS解決の階層を確認
以下のコマンドでDNS解決の流れを観察してください。

```bash
# 1. OSのDNSキャッシュを確認（macOS）
dscacheutil -cachedump -entries Host

# 2. DNSクエリを手動で実行（TTL含む）
dig google.com

# 3. TTLが変化する様子を観察
watch -n 1 'dig google.com | grep -A1 "ANSWER SECTION"'
```

#### Step 3: 実験レポート作成
以下の内容をMarkdownで記録してください。

```markdown
## DNS TTL実験レポート

### 実験1: /etc/hosts変更後のキャッシュ動作
- 変更前のレスポンス:
- 変更直後のレスポンス:
- 5分後のレスポンス:
- 考察:

### 実験2: 実際のドメインのTTL観察
- 対象ドメイン: google.com
- TTL値:
- 5回連続でdigした場合のTTL減少:
- 考察:
```

### 発展課題
- Route 53などのDNSサービスでWeighted Routingを設定し、トラフィック比率を変更してみる
- `dnsmasq`をDockerで起動し、カスタムTTLを設定してキャッシュ動作を観察

---

## 課題2: TLS Handshakeのオーバーヘッドを計測する

### 目的
Keep-Aliveの有無で、TLS Handshakeがレスポンスタイムに与える影響を定量的に計測する。

### 環境構築

1. **Node.jsでHTTPSサーバーを作成**

```javascript
// server.js
const https = require('https');
const fs = require('fs');

// 自己署名証明書を生成（後述）
const options = {
  key: fs.readFileSync('server-key.pem'),
  cert: fs.readFileSync('server-cert.pem')
};

https.createServer(options, (req, res) => {
  res.writeHead(200);
  res.end('Hello Secure World\n');
}).listen(8443);

console.log('HTTPS Server running on https://localhost:8443');
```

2. **自己署名証明書を生成**

```bash
openssl req -nodes -new -x509 -keyout server-key.pem -out server-cert.pem -days 365 \
  -subj "/C=JP/ST=Tokyo/L=Tokyo/O=Test/CN=localhost"
```

3. **サーバー起動**

```bash
node server.js
```

### タスク

#### Step 1: Keep-Alive無効の計測

以下のPythonスクリプトで、毎回新規接続を行います。

```python
# benchmark_no_keepalive.py
import requests
import time

url = 'https://localhost:8443'
times = []

for i in range(100):
    session = requests.Session()  # 毎回新規セッション
    session.verify = False  # 自己署名証明書を許可

    start = time.time()
    response = session.get(url)
    elapsed = time.time() - start

    times.append(elapsed)
    session.close()

avg_time = sum(times) / len(times)
print(f"Average time (No Keep-Alive): {avg_time * 1000:.2f} ms")
```

#### Step 2: Keep-Alive有効の計測

```python
# benchmark_keepalive.py
import requests
import time

url = 'https://localhost:8443'
times = []
session = requests.Session()  # セッションを再利用
session.verify = False

for i in range(100):
    start = time.time()
    response = session.get(url)
    elapsed = time.time() - start

    times.append(elapsed)

avg_time = sum(times) / len(times)
print(f"Average time (Keep-Alive): {avg_time * 1000:.2f} ms")
```

#### Step 3: 結果の分析

```bash
python3 benchmark_no_keepalive.py
python3 benchmark_keepalive.py
```

**期待される結果**
- Keep-Alive無効: 50〜100ms（TLS Handshake含む）
- Keep-Alive有効: 5〜10ms（Handshakeなし）

#### Step 4: Wiresharkでパケットキャプチャ

```bash
# Wiresharkで lo0（ローカルループバック）をキャプチャ
# フィルタ: tcp.port == 8443
```

観察するポイント:
- TLS Handshake（Client Hello, Server Hello, Certificate, Finished）
- Keep-Alive有効時はHandshakeが1回のみ
- Keep-Alive無効時は100回Handshakeが発生

### 実験レポート

```markdown
## TLS Handshake実験レポート

### 計測結果
| 設定 | 平均レスポンスタイム | TLS Handshake発生回数 |
|-----|------------------|-------------------|
| Keep-Alive無効 | ms | 回 |
| Keep-Alive有効 | ms | 回 |

### Wiresharkキャプチャ分析
- TLS Handshakeのパケット数:
- Client Helloのタイミング:
- 考察:

### 実務への示唆
- API Gatewayでの推奨設定:
- モバイルアプリでの注意点:
```

---

## 課題3: HTTP/2のMultiplexingを体感する

### 目的
HTTP/1.1とHTTP/2で、複数リクエストの並行処理がどう違うかを体験する。

### 環境構築

1. **NginxでHTTP/2を有効化**

```nginx
# nginx.conf
server {
    listen 443 ssl http2;
    server_name localhost;

    ssl_certificate /path/to/server-cert.pem;
    ssl_certificate_key /path/to/server-key.pem;

    location / {
        root /usr/share/nginx/html;
    }

    # 意図的に遅延を入れる
    location /slow {
        add_header Content-Type text/plain;
        echo_sleep 1.0;
        echo "Slow response";
    }
}
```

2. **Dockerで起動**

```bash
docker run -d --name nginx-http2 \
  -p 8443:443 \
  -v $(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf \
  -v $(pwd)/server-cert.pem:/etc/nginx/server-cert.pem \
  -v $(pwd)/server-key.pem:/etc/nginx/server-key.pem \
  nginx:alpine
```

### タスク

#### Step 1: HTTP/1.1で10個のスローリクエストを並行実行

```bash
# HTTP/1.1（6並列接続制限）
time (
  for i in {1..10}; do
    curl -k --http1.1 https://localhost:8443/slow &
  done
  wait
)
```

**期待される結果**: 約2秒（6並列 + 4並列の2バッチ）

#### Step 2: HTTP/2で10個のスローリクエストを並行実行

```bash
# HTTP/2（多重化）
time (
  for i in {1..10}; do
    curl -k --http2 https://localhost:8443/slow &
  done
  wait
)
```

**期待される結果**: 約1秒（1コネクションで10並列）

#### Step 3: Chrome DevToolsで確認

1. `https://localhost:8443`にアクセス
2. Network Tab → Protocol列を表示
3. 10個の画像をロードするHTMLを作成

```html
<!DOCTYPE html>
<html>
<body>
  <h1>HTTP/2 Multiplexing Test</h1>
  <script>
    for (let i = 1; i <= 10; i++) {
      fetch('/slow').then(r => r.text()).then(console.log);
    }
  </script>
</body>
</html>
```

### 実験レポート

```markdown
## HTTP/2 Multiplexing実験レポート

### 計測結果
| プロトコル | 10リクエストの合計時間 | コネクション数 |
|----------|-------------------|-----------|
| HTTP/1.1 | 秒 | 本 |
| HTTP/2 | 秒 | 本 |

### Chrome DevToolsの観察
- HTTP/1.1のConnection IDパターン:
- HTTP/2のConnection IDパターン:

### 実務への示唆
- どのようなシーンでHTTP/2が効果的か:
- HTTP/2のデメリット:
```

---

## 課題4: 0-RTTのリプレイアタックを再現する

### 目的
TLS 1.3の0-RTTでリプレイアタックが発生する条件を理解する。

### 環境構築

1. **Goで0-RTT対応のHTTPSサーバーを作成**

```go
// server.go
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
        MaxEarlyData: 1024, // 0-RTTを有効化
    }

    server := &http.Server{
        Addr:      ":8443",
        TLSConfig: config,
    }

    server.ListenAndServeTLS("server-cert.pem", "server-key.pem")
}
```

2. **0-RTTでリクエストを送信するクライアント**

```python
# client_0rtt.py
import ssl
import socket

context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
context.check_hostname = False
context.verify_mode = ssl.CERT_NONE
context.maximum_version = ssl.TLSVersion.TLSv1_3

# 初回接続（セッションチケットを取得）
sock1 = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
ssl_sock1 = context.wrap_socket(sock1, server_hostname='localhost')
ssl_sock1.connect(('localhost', 8443))
ssl_sock1.send(b'POST /api/payment HTTP/1.1\r\nHost: localhost\r\n\r\n')
print(ssl_sock1.recv(1024))
ssl_sock1.close()

# 2回目接続（0-RTTで同じリクエストを再送）
sock2 = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
ssl_sock2 = context.wrap_socket(sock2, server_hostname='localhost')
ssl_sock2.connect(('localhost', 8443))
ssl_sock2.send(b'POST /api/payment HTTP/1.1\r\nHost: localhost\r\n\r\n')
print(ssl_sock2.recv(1024))
ssl_sock2.close()
```

### タスク

1. サーバーを起動し、クライアントを2回実行
2. サーバー側のログで`Payment received #1`と`#2`が表示されることを確認
3. 同じリクエストが2回処理される（リプレイアタック）

### 対策の実装

**冪等キー（Idempotency Key）を実装**

```go
// server_with_idempotency.go
var processedKeys = make(map[string]bool)
var mu sync.Mutex

http.HandleFunc("/api/payment", func(w http.ResponseWriter, r *http.Request) {
    idempotencyKey := r.Header.Get("Idempotency-Key")

    mu.Lock()
    if processedKeys[idempotencyKey] {
        mu.Unlock()
        w.Write([]byte("Already processed"))
        return
    }
    processedKeys[idempotencyKey] = true
    mu.Unlock()

    count := atomic.AddInt64(&counter, 1)
    fmt.Printf("Payment received #%d (Key: %s)\n", count, idempotencyKey)
    w.Write([]byte(fmt.Sprintf("Payment #%d processed", count)))
})
```

### 実験レポート

```markdown
## 0-RTTリプレイアタック実験レポート

### リプレイ攻撃の再現
- 初回リクエストの結果:
- 2回目リクエストの結果:
- サーバー側のカウンター値:

### 冪等キー実装後の結果
- 同じキーでの2回目リクエスト:
- 異なるキーでの2回目リクエスト:

### 実務への示唆
- 0-RTTを有効化すべきAPI:
- 0-RTTを無効化すべきAPI:
- 冪等キーの保存場所（Redis/DB）:
- 冪等キーの有効期限:
```

---

## 成果物

各課題で以下のファイルを作成してください。

```
hands_on_results/
├── task1_dns_ttl_report.md
├── task2_tls_handshake_report.md
├── task3_http2_multiplexing_report.md
└── task4_0rtt_replay_report.md
```

**評価ポイント**
- 定量的なデータ（レスポンスタイム、パケット数）を記録している
- 「なぜそうなるか」を技術的に説明できている
- 実務での判断基準を示せている
