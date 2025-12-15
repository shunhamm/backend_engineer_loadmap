# OS & Concurrency

## なぜ重要か
並行処理の理解不足は、パフォーマンス問題とデッドロックの最大の原因。「なぜNode.jsはシングルスレッドなのに速いのか」「なぜPythonのマルチスレッドは遅いのか」を説明できないと、アーキテクチャ選定を誤る。

---

## 1. Process vs Thread

### 概念の違い

| 概念 | 説明 | メモリ空間 | 切り替えコスト | ユースケース |
|-----|------|----------|-----------|------------|
| **Process** | OSが管理する実行単位 | 独立（隔離） | 高い（数ms） | アプリケーション単位、マルチプロセスサーバー |
| **Thread** | プロセス内の実行単位 | 共有（同じヒープ） | 低い（数μs） | I/O待ち、並行リクエスト処理 |

### プロセスの特徴
- **メモリ隔離**: プロセスAがクラッシュしてもプロセスBに影響しない
- **コンテキストスイッチが重い**: TLB（Translation Lookaside Buffer）のフラッシュが発生
- **IPC（Inter-Process Communication）が必要**: パイプ、ソケット、共有メモリ

### スレッドの特徴
- **メモリ共有**: ヒープ領域を共有、スタック領域は独立
- **コンテキストスイッチが軽い**: TLBは共有
- **データ競合のリスク**: Mutexなどの排他制御が必要

### トレードオフ

| アーキテクチャ | メリット | デメリット | 適用シーン |
|------------|---------|-----------|----------|
| Multi-Process（Nginx, Gunicorn） | 障害隔離、CPU並列性 | メモリ消費大、IPC必要 | CPUバウンドな処理 |
| Multi-Thread（Apache prefork） | メモリ効率、データ共有 | データ競合、デバッグ困難 | I/Oバウンドな処理 |
| Event Loop（Node.js, Nginx） | メモリ効率最大 | CPU処理でブロック | I/O多、CPU処理少 |

### アンチパターン

❌ **Node.jsで重いCPU処理を実行**
```javascript
// 悪い例: イベントループがブロックされる
app.get('/slow', (req, res) => {
  let result = 0;
  for (let i = 0; i < 1e9; i++) {
    result += i;
  }
  res.json({ result });
});
```
→ この処理中、他のすべてのリクエストがブロックされる

**対策**: Worker Threadsまたは別プロセスにオフロード
```javascript
// 良い例
const { Worker } = require('worker_threads');

app.get('/slow', (req, res) => {
  const worker = new Worker('./cpu-heavy.js');
  worker.on('message', result => res.json({ result }));
});
```

❌ **PythonのGIL（Global Interpreter Lock）を理解せずマルチスレッド化**
```python
# 悪い例: CPUバウンドな処理はGILで1スレッドしか実行されない
import threading

def cpu_heavy():
    result = sum(range(10**7))

threads = [threading.Thread(target=cpu_heavy) for _ in range(4)]
for t in threads:
    t.start()
# → 4コア搭載でも1コアしか使われない
```

**対策**: `multiprocessing`を使う（プロセス分離でGIL回避）

---

## 2. Blocking I/O vs Non-blocking I/O

### Blocking I/Oの問題

```python
# Blocking I/O
import socket

sock = socket.socket()
sock.connect(('example.com', 80))
sock.send(b'GET / HTTP/1.1\r\n\r\n')
data = sock.recv(1024)  # ← ここでスレッドが停止（カーネルからの応答待ち）
```

**問題**: 1スレッドが1接続しか処理できない
- 1000並行接続 = 1000スレッド必要
- スレッド作成コスト: メモリ1MB/thread × 1000 = 1GB
- コンテキストスイッチのオーバーヘッド

### Non-blocking I/Oの仕組み

```javascript
// Node.jsの非同期I/O
const fs = require('fs');

fs.readFile('file.txt', (err, data) => {
  console.log(data);
});
console.log('This runs immediately');
```

**動作**:
1. `fs.readFile()`はI/O操作をOSに委譲（システムコール）
2. すぐにリターン（ブロックしない）
3. OSがI/O完了をイベントループに通知
4. コールバックが実行される

### I/O Multiplexing（select / epoll / kqueue）

| 方式 | OS | 最大接続数 | パフォーマンス | 使用例 |
|------|----|---------|-----------|----|
| select | Unix系, Windows | 1024（FD_SETSIZE） | O(n) | 古いシステム |
| poll | Unix系 | 無制限 | O(n) | - |
| epoll | Linux | 無制限 | O(1) | Nginx, Node.js |
| kqueue | BSD, macOS | 無制限 | O(1) | macOSのNode.js |

**epollの利点**:
- カーネルがready状態のFD（ファイルディスクリプタ）だけを返す
- 1000接続でも10個だけreadyなら、10個だけ処理

### トレードオフ

| アーキテクチャ | スレッド数 | メモリ使用量 | C10K問題対応 | CPU使用率 |
|------------|---------|----------|---------|---------|
| Blocking I/O（Apache prefork） | 接続数と同じ | 高い（1MB/conn） | 不可 | 高い（コンテキストスイッチ） |
| Non-blocking I/O（Nginx, Node.js） | CPUコア数 | 低い | 可能 | 低い |

### アンチパターン

❌ **非同期処理内で同期的なI/Oを実行**
```javascript
// 悪い例
app.get('/user', async (req, res) => {
  const data = fs.readFileSync('user.json'); // ← イベントループをブロック
  res.json(data);
});

// 良い例
app.get('/user', async (req, res) => {
  const data = await fs.promises.readFile('user.json');
  res.json(data);
});
```

❌ **データベースの接続プールを使わない**
```python
# 悪い例: 毎回TCP接続を確立（3-way handshake）
for req in requests:
    conn = psycopg2.connect(dsn)
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users")
    conn.close()

# 良い例: 接続プールで再利用
pool = psycopg2.pool.SimpleConnectionPool(10, 20, dsn=dsn)
for req in requests:
    conn = pool.getconn()
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users")
    pool.putconn(conn)
```

---

## 3. Memory: Stack vs Heap

### スタック領域（Stack）

**特徴**:
- 関数呼び出しの局所変数、引数、戻りアドレスを保存
- LIFO（Last In First Out）構造
- サイズ制限あり（Linux: 8MB、macOS: 512KB）
- 自動的に解放（関数リターン時）

**スタックオーバーフロー**:
```python
# 悪い例: 無限再帰
def recursive():
    return recursive()  # RecursionError: maximum recursion depth exceeded

recursive()
```

**対策**:
- 再帰の深さを制限
- 末尾再帰最適化（言語による）
- イテレーションに書き換え

### ヒープ領域（Heap）

**特徴**:
- 動的に割り当てられるメモリ（malloc, new）
- サイズ制限は物理メモリ次第
- 手動または自動（GC）で解放

**メモリリーク**:
```javascript
// 悪い例: グローバル変数への無限追加
const cache = [];
setInterval(() => {
  cache.push(new Array(10000)); // 10秒ごとにメモリが増え続ける
}, 10000);
```

**対策**:
- WeakMap/WeakSetを使う（参照がなくなると自動削除）
- TTL付きキャッシュ（Redis, memcached）
- メモリプロファイリング（Node.js: `--inspect`）

### メモリ管理のトレードオフ

| 言語 | メモリ管理 | メリット | デメリット | 適用シーン |
|------|----------|---------|-----------|----------|
| C/C++ | 手動（malloc/free） | 最速、メモリ効率最大 | メモリリーク、解放後参照 | OSカーネル、組み込み |
| Go | GC（Mark & Sweep） | メモリリークしにくい | GCのStop-The-World | API、マイクロサービス |
| Java | GC（Generational） | 自動管理、チューニング可能 | GCのオーバーヘッド | エンタープライズ |
| Rust | 所有権システム | GCなし、メモリ安全 | 学習コスト高 | 低レイテンシ、CLI |

### アンチパターン

❌ **Node.jsで巨大なJSONを一度にメモリに読み込む**
```javascript
// 悪い例: 1GB のJSONファイル
const data = JSON.parse(fs.readFileSync('huge.json')); // ヒープ不足でクラッシュ

// 良い例: ストリーム処理
const stream = fs.createReadStream('huge.json');
const parser = JSONStream.parse('*');
stream.pipe(parser).on('data', (obj) => {
  // 1オブジェクトずつ処理
});
```

❌ **Goでグローバルマップを複数ゴルーチンから更新**
```go
// 悪い例: データ競合（Race Condition）
var cache = make(map[string]string)

go func() {
    cache["key1"] = "value1"
}()

go func() {
    cache["key2"] = "value2"
}()
// → fatal error: concurrent map writes

// 良い例: sync.Mutex
var mu sync.Mutex
mu.Lock()
cache["key1"] = "value1"
mu.Unlock()
```

---

## 4. 実務での典型的な問題

### ケース1: Node.jsのイベントループブロック
**症状**: 1つのリクエストが遅いと全体が遅くなる
**原因**: CPU処理、同期I/O、Crypto（bcrypt）
**解決**: Worker Threads、bcryptのAsync版、ストリーム処理

### ケース2: データベース接続プール枯渇
**症状**: 突然 "Too many connections" エラー
**原因**: 接続プールの上限を超えるリクエスト
**解決**: Connection Pool Sizeの調整（通常 CPU Core × 2 + 1）

### ケース3: マルチスレッドのデータ競合
**症状**: まれに不正なデータが返る
**原因**: 複数スレッドが同じ変数を同時更新
**解決**: Mutex、Atomic操作、Immutableデータ構造

---

## まとめ: 判断のポイント

1. **I/Oバウンドな処理 → Non-blocking I/O（Node.js, Nginx）**
   - API Gateway、WebSocketサーバー

2. **CPUバウンドな処理 → Multi-Process（Gunicorn, Go）**
   - 画像処理、データ集計、機械学習推論

3. **リアルタイム性重視 → GCなし（Rust, C++）**
   - HFT（高頻度取引）、ゲームサーバー

4. **開発速度重視 → GC言語（Go, Java, Node.js）**
   - SaaS、内製ツール

5. **メモリ共有が必要 → Multi-Thread（注意深く）**
   - キャッシュサーバー、セッション管理

6. **障害隔離が必要 → Multi-Process**
   - Worker Queue（Celery, Sidekiq）
