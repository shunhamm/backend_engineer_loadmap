# Internet & HTTP Deep Dive

## なぜ重要か：本番で起こる致命的なパフォーマンス問題

### Pain Point 1: API Gatewayが300ms遅い

```
【実際の障害例】
API Gatewayのレスポンスタイムが300msだが、バックエンドのアプリは50msしかかかっていない。
調査すると、毎回TLSハンドシェイクが発生していた（Keep-Alive無効）。

原因: ALBのアイドルタイムアウトが短すぎた（10秒）
影響: 全APIリクエストが250ms余計にかかる、ユーザー体験の悪化
```

### Pain Point 2: DNSフェイルオーバーが効かない

```
【実際の障害例】
障害発生後、フェイルオーバー用のDNSレコードに切り替えたが、20分経ってもトラフィックが旧サーバーに流れ続けた。

原因: TTL=3600秒（1時間）に設定していた
影響: 障害時間が20分延長、ユーザーがサービスを利用できない
```

### Pain Point 3: HTTP/2にしたら逆に遅くなった

```
【実際の障害例】
HTTP/2に移行したが、パフォーマンスが改善しないどころか、一部のリソースが遅くなった。

原因: Domain Sharding（HTTP/1.1時代の最適化）をそのまま残していた
影響: 複数ドメインへのコネクション確立で、逆にオーバーヘッドが増加
```

**これらの失敗は、ネットワークレイヤーの理解不足が原因。本章ではこれらを解決する。**

---

## 1. DNS（Domain Name System）：フェイルオーバーの鍵

### 典型的な失敗：TTLの設定ミス

<details>
<summary><strong>❌ このDNS設定の問題は？（タップして考える）</strong></summary>

```
example.com.  IN  A  192.0.2.1
TTL: 86400 (24時間)
```

**答え**: 障害発生時、DNSレコードを切り替えても、最大24時間は旧IPにトラフィックが流れ続ける。

**理由**:
- クライアント（ブラウザ、ISPのDNSキャッシュ）がTTLの間はDNSを再問い合わせしない
- フェイルオーバーが効かない

</details>

---

### DNSレコードのフロー（モバイル最適化図）

```mermaid
graph TD
    A[ユーザーがexample.comにアクセス] --> B{ブラウザDNSキャッシュ}
    B -->|キャッシュあり| C[キャッシュされたIPを使用]
    B -->|キャッシュなし| D[ISPのDNSサーバーに問い合わせ]
    D --> E{ISPのDNSキャッシュ}
    E -->|キャッシュあり<br/>TTL内| F[キャッシュされたIPを返す]
    E -->|キャッシュなし<br/>TTL切れ| G[権威DNSサーバーに問い合わせ]
    G --> H[Aレコード: 192.0.2.1<br/>TTL: 3600秒]
    H --> I[ISPがキャッシュ]
    I --> F
    F --> J[ユーザーに192.0.2.1を返す]
    C --> K[192.0.2.1に接続]
    J --> K

    style F fill:#ffd43b
    style H fill:#51cf66
```

**問題**: TTLが長いと、DNSレコードを変更しても、キャッシュが切れるまで反映されない。

---

<details>
<summary><strong>📚 基礎原理：Aレコード vs CNAMEレコード</strong></summary>

### Aレコード（Address Record）

```
example.com.  IN  A  192.0.2.1
```

- **直接IPアドレスを指定**
- **APEXドメイン**（example.com）で使用可能
- **TTL**: 300秒〜3600秒が一般的

### CNAMEレコード（Canonical Name）

```
www.example.com.  IN  CNAME  example.cdn.cloudflare.net.
```

- **別のドメインへのエイリアス**
- **サブドメイン**（www.example.com）でのみ使用可能
- **メリット**: CDNのIP変更に自動追従
- **デメリット**: APEXドメインでは使用不可（DNSの仕様上）

### なぜAPEXドメインでCNAMEが使えないのか？

DNSの仕様（RFC 1034）により、CNAMEレコードは他のレコード（MX、TXTなど）と共存できない。APEXドメインには通常、MXレコード（メール）やNSレコード（ネームサーバー）が必要なため、CNAMEを使えない。

</details>

---

### ✅ 正しい実装：TTLの動的調整

```bash
# 通常時（安定稼働中）
example.com.  IN  A  192.0.2.1
TTL: 3600  # 1時間

# フェイルオーバー準備（切り替え24時間前）
example.com.  IN  A  192.0.2.1
TTL: 300   # 5分

# フェイルオーバー実行
example.com.  IN  A  192.0.2.2  # 新しいIP
TTL: 300   # 5分（まだ短いまま）

# フェイルオーバー完了（24時間後）
example.com.  IN  A  192.0.2.2
TTL: 3600  # 1時間に戻す
```

**重要ポイント**:
1. **通常時はTTL=3600秒**（DNS負荷を抑える）
2. **切り替え24時間前にTTL=300秒**（素早くフェイルオーバー）
3. **切り替え後、24時間経ってからTTL=3600秒に戻す**

---

### トレードオフ：TTL設定の選択

| TTL値 | メリット | デメリット | DNS負荷 | 適用シーン |
|------|---------|-----------|--------|-----------|
| **60秒** | 最速の切り替え | 非常に高負荷 | 60倍 | 障害対応中 |
| **300秒** | 素早い切り替え | 高負荷 | 12倍 | フェイルオーバー準備 |
| **3600秒** | 低負荷、低コスト | 切り替えに1時間 | 1倍 | 安定稼働中 |
| **86400秒** | 最低負荷 | 切り替えに24時間 | 0.08倍 | 使用禁止（危険） |

<details>
<summary><strong>💡 クイズ: Blue-Green Deploymentで、DNS切り替え時のTTLは？</strong></summary>

**状況**: Blue環境からGreen環境に切り替える。ユーザーへの影響を最小限にしたい。

**選択肢**:
1. TTL=60秒
2. TTL=300秒
3. TTL=3600秒

**答え**: **2. TTL=300秒**

**理由**:
- 60秒は短すぎてDNS負荷が高い
- 3600秒は長すぎて切り替えに1時間かかる
- **300秒（5分）が実務的なバランス**

**事前準備**: 切り替え24時間前にTTL=300秒に短縮しておく

</details>

---

## 2. HTTP/2 & HTTP/3：多重化の恩恵と罠

### 典型的な失敗：Domain Sharding の逆効果

```html
<!-- ❌ HTTP/1.1時代の最適化をHTTP/2でも使っている -->
<script src="https://static1.example.com/app.js"></script>
<script src="https://static2.example.com/lib.js"></script>
<img src="https://static3.example.com/logo.png">
<img src="https://static4.example.com/banner.png">
```

**問題**: HTTP/2では、複数ドメインへのコネクション確立がオーバーヘッドになる。

---

### HTTP/1.1 vs HTTP/2 の違い（モバイル最適化図）

```mermaid
graph TD
    A[HTTP/1.1] --> B[1コネクション<br/>= 1リクエスト]
    B --> C[6リクエスト<br/>= 6コネクション]
    C --> D[6回のTLS Handshake<br/>= 12 RTT]

    E[HTTP/2] --> F[1コネクション<br/>= 複数リクエスト<br/>多重化]
    F --> G[6リクエスト<br/>= 1コネクション]
    G --> H[1回のTLS Handshake<br/>= 2 RTT]

    style D fill:#ff6b6b
    style H fill:#51cf66
```

**HTTP/2のメリット**: 1つのTCPコネクションで複数リクエストを並行処理（多重化）

---

<details>
<summary><strong>📚 基礎原理：HTTP/2の主要機能</strong></summary>

### 1. 多重化（Multiplexing）

```
HTTP/1.1:
conn1: request1 → response1
conn2: request2 → response2
conn3: request3 → response3

HTTP/2:
conn1: request1, request2, request3 → response1, response2, response3（並行）
```

### 2. ヘッダー圧縮（HPACK）

```
HTTP/1.1（毎回送信）:
Cookie: session=abc123xyz...（500バイト）
User-Agent: Mozilla/5.0...（100バイト）

HTTP/2（圧縮+差分送信）:
:path: /api/user
Cookie: [ref:1]（前回のCookieを参照）
```

### 3. サーバープッシュ（非推奨）

```
Client → Server: GET /index.html
Server → Client:
  - 200 OK index.html
  - PUSH_PROMISE /style.css（クライアントがリクエストする前に送信）
```

**問題**: クライアントがキャッシュ済みでも送信してしまう
**現状**: ChromeやNginxは2022年以降非推奨

</details>

---

### ✅ 正しい実装：HTTP/2では1ドメインに統合

```html
<!-- ✅ HTTP/2では1つのドメインにまとめる -->
<script src="https://static.example.com/app.js"></script>
<script src="https://static.example.com/lib.js"></script>
<img src="https://static.example.com/logo.png">
<img src="https://static.example.com/banner.png">
```

**理由**: 1つのTCP/TLSコネクションで全リソースを多重化して取得できる

---

### HTTP/3（QUIC）の違い

```mermaid
graph TD
    A[HTTP/2<br/>TCP-based] --> B[パケットロス1つ<br/>→ 全ストリーム停止<br/>HOL Blocking]
    B --> C[Head-of-Line Blocking]

    D[HTTP/3<br/>UDP-based QUIC] --> E[パケットロス1つ<br/>→ そのストリームのみ停止]
    E --> F[他のストリームは<br/>影響を受けない]

    style C fill:#ff6b6b
    style F fill:#51cf66
```

**HTTP/3のメリット**: パケットロス耐性、0-RTT接続再開

---

### トレードオフ：プロトコルの選択

| プロトコル | メリット | デメリット | 適用シーン |
|----------|---------|-----------|----------|
| **HTTP/1.1** | デバッグ容易、軽量 | コネクション数制限 | 社内API、レガシー |
| **HTTP/2** | 多重化、ヘッダー圧縮 | HOL Blocking（TCP） | API Gateway、CDN |
| **HTTP/3** | パケットロス耐性、0-RTT | 実装複雑 | 動画配信、モバイル |

<details>
<summary><strong>💡 クイズ: モバイルアプリのAPIで、どのプロトコルを選ぶ？</strong></summary>

**状況**: モバイルアプリ（4G/5G）でAPI通信。パケットロスが発生しやすい環境。

**選択肢**:
1. HTTP/1.1
2. HTTP/2
3. HTTP/3

**答え**: **3. HTTP/3**

**理由**:
- モバイル回線はパケットロスが多い
- HTTP/2はTCPベースでHOL Blockingが発生
- **HTTP/3（QUIC）はUDPベースでパケットロス耐性が高い**

**注意**: HTTP/3はまだ実装が複雑なので、HTTP/2から始めてもOK

</details>

---

## 3. TLS Handshake：レイテンシの最大のボトルネック

### 典型的な失敗：Keep-Aliveを無効化している

```nginx
# ❌ Keep-Aliveを無効化
keepalive_timeout 0;
```

**問題**: 毎回TLSハンドシェイク（2-RTT）が発生

**計算例**:
- 1リクエスト = 2-RTT（TLS 1.2）= 100ms（東京→ロサンゼルス）
- 10リクエスト = 1000ms（1秒）の無駄

---

### TLS 1.2 vs TLS 1.3 Handshake（モバイル最適化図）

```mermaid
graph TD
    A[TLS 1.2<br/>2-RTT] --> B[Client: ClientHello]
    B --> C[Server: ServerHello<br/>Certificate<br/>ServerHelloDone]
    C --> D[Client: ClientKeyExchange<br/>ChangeCipherSpec<br/>Finished]
    D --> E[Server: ChangeCipherSpec<br/>Finished]
    E --> F[暗号化通信開始<br/>合計: 2往復]

    G[TLS 1.3<br/>1-RTT] --> H[Client: ClientHello<br/>+ KeyShare]
    H --> I[Server: ServerHello<br/>+ Certificate<br/>+ Finished]
    I --> J[暗号化通信開始<br/>合計: 1往復]

    style F fill:#ffd43b
    style J fill:#51cf66
```

**TLS 1.3のメリット**: ハンドシェイクが1-RTTで完了（TLS 1.2の半分）

---

<details>
<summary><strong>📚 基礎原理：セッション再開の仕組み</strong></summary>

### 1. Session ID（ステートフル）

```
Client → Server: ClientHello + Session ID
Server → Client: ServerHello（セッション情報を再利用）
→ ハンドシェイク省略（1-RTT）
```

**問題**: サーバー側にセッション状態を保存（メモリ消費）

### 2. Session Ticket（ステートレス）

```
Client → Server: ClientHello + Session Ticket（暗号化されたセッション情報）
Server → Client: ServerHello（チケットを検証）
→ ハンドシェイク省略（1-RTT）
```

**メリット**: サーバー側は状態を持たない（スケールしやすい）

### 3. 0-RTT（TLS 1.3）

```
Client → Server: ClientHello + 暗号化されたHTTPリクエスト
Server → Client: 暗号化されたHTTPレスポンス
→ ハンドシェイク不要（0-RTT）
```

**危険**: リプレイアタックのリスク（冪等なGETのみで使用）

</details>

---

### ✅ 正しい実装：Keep-AliveとTLS 1.3

```nginx
# ✅ Keep-Aliveを有効化
keepalive_timeout 65;
keepalive_requests 100;

# ✅ TLS 1.3を有効化
ssl_protocols TLSv1.2 TLSv1.3;

# ✅ Session Ticketを有効化
ssl_session_tickets on;
ssl_session_timeout 10m;
```

**効果**:
- 初回リクエスト: 1-RTT（TLS 1.3）
- 2回目以降: 0-RTT（Keep-Alive）

---

### トレードオフ：TLS設定の選択

| 設定 | メリット | デメリット | RTT | 適用シーン |
|------|---------|-----------|-----|-----------|
| **TLS 1.2** | 互換性高い | 2-RTT遅い | 2 | レガシー対応 |
| **TLS 1.3** | 1-RTTで高速 | 古いクライアント非対応 | 1 | モダンAPI |
| **0-RTT** | さらに高速 | リプレイアタック | 0 | 冪等なGETのみ |
| **Keep-Alive** | コネクション再利用 | メモリ消費 | 0 | 推奨 |

<details>
<summary><strong>💡 クイズ: 0-RTTを有効化すべきか？</strong></summary>

**状況**: ECサイトのAPI。GET /api/products（商品一覧）で使用。

**選択肢**:
1. 0-RTTを有効化（GET /api/products）
2. 0-RTTを有効化（POST /api/orders）
3. 0-RTTを無効化

**答え**: **1. 0-RTTを有効化（GET /api/products）**

**理由**:
- **GET /api/products は冪等**（何度実行しても同じ結果）
- POST /api/orders は非冪等（2回実行すると2重注文）
- **0-RTTはリプレイアタックのリスクがあるため、冪等な操作のみで使用**

</details>

---

## まとめ：シニアエンジニアの判断基準

### 1. DNS設定は変更の頻度で決める
- **安定期**: TTL=3600秒（1時間）
- **切り替え準備**: TTL=300秒（5分）
- **障害対応中**: TTL=60秒（1分）

### 2. HTTP/2は使うが、サーバープッシュは使わない
- 多重化とヘッダー圧縮の恩恵は大きい
- サーバープッシュは逆効果（2022年以降非推奨）
- **1ドメインに統合**（Domain Sharding禁止）

### 3. TLSハンドシェイクはKeep-Aliveとセッション再開で最適化
- **TLS 1.3**: 1-RTTで高速
- **Keep-Alive**: 2回目以降は0-RTT相当
- **0-RTT**: 冪等なGETのみで使用

### 4. パケットロスが多い環境ではHTTP/3
- モバイル回線、動画配信
- HTTP/2のHOL Blocking問題を解決

---

## AI Mentor プロンプト

このセクションをChatGPT/Claude等のAIに貼り付けて、対話形式で理解を深めてください。

### プロンプト1: DNS TTLの判断

```
あなたはシニアバックエンドエンジニアです。私がDNS TTLの設定について理解できているか、Socratic Methodで確認してください。

【シナリオ】
本番環境のDNSレコードで、TTL=86400秒（24時間）に設定されています。
明日、Blue-Green Deploymentで新環境に切り替える予定です。

【段階的な質問】
1. 「現在のTTL=86400秒で、明日すぐに切り替えた場合、何が起こりますか？」
   → 私の回答を待つ

2. 「では、切り替え前にTTLを短くする必要がありますね。何秒にすべきですか？いつ変更しますか？」
   → 私の回答を待つ
   → TTL=300秒を提案したら「なぜ60秒ではなく300秒ですか？」

3. 「切り替え後、TTLをいつ元に戻しますか？」
   → 私の回答を待つ

4. 「CNAMEレコードとAレコード、どちらを使いますか？APEXドメインでCNAMEが使えない理由は？」
   → 私の回答を待つ

【評価基準】
- TTLのトレードオフ（DNS負荷 vs 切り替え速度）
- 事前準備の重要性
- CNAMEの制限理解

私が回答するたびに、理解度を確認し、次の質問に進んでください。
```

---

### プロンプト2: HTTP/2の最適化

```
あなたはシニアバックエンドエンジニアです。以下のシナリオで、HTTP/2の最適化について判断力を養成してください。

【シナリオ】
現在HTTP/1.1で、4つのサブドメイン（static1〜4.example.com）からリソースを読み込んでいます。
HTTP/2に移行する予定です。

【段階的な質問】
1. 「HTTP/2に移行する際、Domain Sharding（4つのサブドメイン）はそのまま残すべきですか？」
   → 私の回答を待つ

2. 「なぜHTTP/1.1ではDomain Shardingが有効で、HTTP/2では逆効果ですか？」
   → 私の回答を待つ
   → 多重化を説明したら「では、何ドメインにまとめるべきですか？」

3. 「HTTP/2のサーバープッシュは使うべきですか？」
   → 私の回答を待つ
   → 非推奨と答えたら「なぜ非推奨になったのですか？」

4. 「モバイルアプリでパケットロスが多い場合、HTTP/2とHTTP/3のどちらを選びますか？」
   → 私の回答を待つ

【評価基準】
- HTTP/1.1とHTTP/2の違い理解
- Domain Shardingのトレードオフ
- HTTP/3の適用シーン

私が回答するたびに、理解度を確認し、次の質問に進んでください。
```

---

### プロンプト3: TLS Handshakeの最適化

```
あなたはシニアバックエンドエンジニアです。以下のシナリオで、TLS Handshakeの最適化について判断してください。

【シナリオ】
API Gatewayのレスポンスタイムが300msだが、バックエンドのアプリは50msしかかかっていない。
調査すると、毎回TLS Handshakeが発生していることが判明。

【段階的な質問】
1. 「なぜ毎回TLS Handshakeが発生しているのですか？」
   → 私の回答を待つ
   → Keep-Aliveを挙げたら「Keep-Aliveのタイムアウトは何秒に設定すべきですか？」

2. 「TLS 1.2とTLS 1.3、どちらを使うべきですか？レイテンシの違いは？」
   → 私の回答を待つ
   → TLS 1.3を選んだら「TLS 1.3のハンドシェイクは何RTTですか？」

3. 「0-RTTを有効化すべきですか？リスクは何ですか？」
   → 私の回答を待つ
   → リプレイアタックを挙げたら「どの操作なら0-RTTを使えますか？」

4. 「Session TicketとSession ID、どちらを使うべきですか？」
   → 私の回答を待つ

【評価基準】
- Keep-Aliveの重要性理解
- TLS 1.3の1-RTT理解
- 0-RTTのリスク理解

私が回答するたびに、理解度を確認し、次の質問に進んでください。
```

---

**これらのプロンプトをAIに貼り付けて、対話形式で学習してください。間違えても大丈夫です。シニアエンジニアは「失敗から学ぶ」ことを知っています。**
