# OS & Concurrency - 実践課題

## 課題1: Node.jsのイベントループブロックを検証する

### 目的
イベントループがブロックされると、他のすべてのリクエストが遅延することを体験する。

### 環境構築

**1. Node.jsサーバーを作成**

```javascript
// server.js
const express = require('express');
const app = express();

// 軽量なエンドポイント
app.get('/fast', (req, res) => {
  res.json({ message: 'Fast response' });
});

// CPUバウンドな処理（ブロッキング）
app.get('/slow', (req, res) => {
  const start = Date.now();
  let result = 0;

  // 5秒間CPUを占有
  while (Date.now() - start < 5000) {
    result += Math.random();
  }

  res.json({ message: 'Slow response', result });
});

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

**2. サーバー起動**
```bash
npm install express
node server.js
```

### タスク

#### Step 1: イベントループブロックを確認

以下のコマンドを**別々のターミナル**で同時に実行してください。

```bash
# ターミナル1: /slow を実行（5秒かかる）
time curl http://localhost:3000/slow

# ターミナル2: /fast を実行（通常は即座に返る）
time curl http://localhost:3000/fast
```

**観察ポイント**:
- `/fast`は通常1ms未満で返るはずが、`/slow`実行中は5秒待たされる

#### Step 2: Worker Threadsで解決

```javascript
// server_with_worker.js
const express = require('express');
const { Worker } = require('worker_threads');
const app = express();

app.get('/fast', (req, res) => {
  res.json({ message: 'Fast response' });
});

app.get('/slow', (req, res) => {
  const worker = new Worker('./worker.js');

  worker.on('message', (result) => {
    res.json({ message: 'Slow response', result });
  });

  worker.on('error', (err) => {
    res.status(500).json({ error: err.message });
  });
});

app.listen(3000);
```

```javascript
// worker.js
const { parentPort } = require('worker_threads');

const start = Date.now();
let result = 0;

while (Date.now() - start < 5000) {
  result += Math.random();
}

parentPort.postMessage(result);
```

#### Step 3: 同じテストを実行

```bash
# ターミナル1
time curl http://localhost:3000/slow

# ターミナル2
time curl http://localhost:3000/fast
```

**観察ポイント**:
- `/fast`が即座に返る（1ms未満）
- Worker ThreadでCPU処理がイベントループから分離された

### 実験レポート

```markdown
## イベントループブロック実験レポート

### 実験1: ブロッキングあり
- /slow のレスポンスタイム:
- /fast のレスポンスタイム（/slow実行中）:
- 考察:

### 実験2: Worker Threads使用
- /slow のレスポンスタイム:
- /fast のレスポンスタイム（/slow実行中）:
- 考察:

### 実務への示唆
- Worker Threadsを使うべき処理:
- イベントループに残すべき処理:
```

---

## 課題2: データベース接続プールの挙動を観察する

### 目的
接続プールのサイズ設定が、同時接続数とパフォーマンスに与える影響を理解する。

### 環境構築

**1. Docker ComposeでPostgreSQLを起動**

```yaml
# docker-compose.yml
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: testdb
    ports:
      - "5432:5432"
```

```bash
docker-compose up -d
```

**2. Pythonでテストスクリプトを作成**

```python
# connection_pool_test.py
import time
from sqlalchemy import create_engine, text
from concurrent.futures import ThreadPoolExecutor, as_completed

DATABASE_URL = "postgresql://user:password@localhost:5432/testdb"

def test_pool(pool_size, max_overflow, concurrent_requests):
    engine = create_engine(
        DATABASE_URL,
        pool_size=pool_size,
        max_overflow=max_overflow,
        pool_pre_ping=True
    )

    def execute_query(query_id):
        start = time.time()
        try:
            with engine.connect() as conn:
                # 意図的に遅いクエリ（2秒）
                conn.execute(text("SELECT pg_sleep(2)"))
                elapsed = time.time() - start
                return query_id, elapsed, "Success"
        except Exception as e:
            elapsed = time.time() - start
            return query_id, elapsed, str(e)

    # 同時実行
    with ThreadPoolExecutor(max_workers=concurrent_requests) as executor:
        futures = [executor.submit(execute_query, i) for i in range(concurrent_requests)]
        results = [future.result() for future in as_completed(futures)]

    # 結果表示
    print(f"\n=== Pool: {pool_size}, Overflow: {max_overflow}, Requests: {concurrent_requests} ===")
    for query_id, elapsed, status in sorted(results):
        print(f"Query {query_id}: {elapsed:.2f}s - {status}")

    engine.dispose()

# テストケース
test_pool(pool_size=5, max_overflow=0, concurrent_requests=10)  # 5接続で10リクエスト
test_pool(pool_size=5, max_overflow=5, concurrent_requests=10)  # 最大10接続
test_pool(pool_size=10, max_overflow=0, concurrent_requests=10) # 10接続
```

### タスク

#### Step 1: 接続プール枯渇を確認

```bash
pip install sqlalchemy psycopg2-binary
python connection_pool_test.py
```

**期待される結果**:
```
=== Pool: 5, Overflow: 0, Requests: 10 ===
Query 0: 2.01s - Success
Query 1: 2.01s - Success
Query 2: 2.01s - Success
Query 3: 2.01s - Success
Query 4: 2.01s - Success
Query 5: 4.02s - Success  ← 2回目のバッチ（待機発生）
Query 6: 4.02s - Success
Query 7: 4.02s - Success
Query 8: 4.02s - Success
Query 9: 4.02s - Success
```

#### Step 2: PostgreSQL側で接続数を確認

```bash
# 別ターミナルで実行
docker exec -it <container_id> psql -U user -d testdb

# 接続数確認
SELECT count(*), state FROM pg_stat_activity GROUP BY state;
```

#### Step 3: タイムアウトを発生させる

```python
# pool_sizeを小さくし、timeoutを短くする
engine = create_engine(
    DATABASE_URL,
    pool_size=2,
    max_overflow=0,
    pool_timeout=3  # 3秒でタイムアウト
)

test_pool(pool_size=2, max_overflow=0, concurrent_requests=10)
```

**期待される結果**:
```
Query 5: 3.00s - TimeoutError: QueuePool limit exceeded
```

### 実験レポート

```markdown
## 接続プール実験レポート

### 実験1: Pool=5, Overflow=0, Requests=10
- 最初の5リクエストのレスポンスタイム:
- 次の5リクエストのレスポンスタイム:
- 考察:

### 実験2: Pool=5, Overflow=5, Requests=10
- すべてのリクエストのレスポンスタイム:
- 考察:

### 実験3: Timeout設定
- タイムアウトが発生したリクエスト数:
- 考察:

### 実務への示唆
- 接続プールの推奨サイズ計算式:
- タイムアウトの推奨値:
```

---

## 課題3: マルチスレッドのデータ競合を再現する

### 目的
Mutexなしでのデータ競合を体験し、Atomic操作の効果を確認する。

### 環境構築

**Goでテストコードを作成**

```go
// race_condition.go
package main

import (
    "fmt"
    "sync"
)

var counter int

func increment(wg *sync.WaitGroup) {
    defer wg.Done()
    for i := 0; i < 1000; i++ {
        counter++  // データ競合
    }
}

func main() {
    var wg sync.WaitGroup

    // 100 goroutineで1000回ずつインクリメント
    for i := 0; i < 100; i++ {
        wg.Add(1)
        go increment(&wg)
    }

    wg.Wait()
    fmt.Printf("Expected: 100000, Actual: %d\n", counter)
}
```

### タスク

#### Step 1: データ競合を確認

```bash
go run race_condition.go
go run race_condition.go
go run race_condition.go
```

**期待される結果** (実行ごとに異なる):
```
Expected: 100000, Actual: 87234
Expected: 100000, Actual: 91456
Expected: 100000, Actual: 89012
```

#### Step 2: Goのrace detectorで検出

```bash
go run -race race_condition.go
```

**出力**:
```
==================
WARNING: DATA RACE
Write at 0x... by goroutine 7:
  main.increment()
      race_condition.go:11 +0x...
...
```

#### Step 3: Mutexで修正

```go
// race_condition_fixed.go
package main

import (
    "fmt"
    "sync"
)

var counter int
var mu sync.Mutex

func increment(wg *sync.WaitGroup) {
    defer wg.Done()
    for i := 0; i < 1000; i++ {
        mu.Lock()
        counter++
        mu.Unlock()
    }
}

func main() {
    var wg sync.WaitGroup

    for i := 0; i < 100; i++ {
        wg.Add(1)
        go increment(&wg)
    }

    wg.Wait()
    fmt.Printf("Expected: 100000, Actual: %d\n", counter)
}
```

```bash
go run race_condition_fixed.go
# 結果: Expected: 100000, Actual: 100000
```

#### Step 4: Atomic操作でさらに最適化

```go
// race_condition_atomic.go
package main

import (
    "fmt"
    "sync"
    "sync/atomic"
)

var counter int64

func increment(wg *sync.WaitGroup) {
    defer wg.Done()
    for i := 0; i < 1000; i++ {
        atomic.AddInt64(&counter, 1)
    }
}

func main() {
    var wg sync.WaitGroup

    for i := 0; i < 100; i++ {
        wg.Add(1)
        go increment(&wg)
    }

    wg.Wait()
    fmt.Printf("Expected: 100000, Actual: %d\n", counter)
}
```

#### Step 5: パフォーマンス比較

```bash
# Mutex版
time go run race_condition_fixed.go

# Atomic版
time go run race_condition_atomic.go
```

### 実験レポート

```markdown
## データ競合実験レポート

### 実験1: Mutexなし
- 5回実行した結果:
- データ競合が発生する理由:

### 実験2: Mutex使用
- 実行時間:
- 正確性:

### 実験3: Atomic操作使用
- 実行時間:
- 正確性:
- Mutexとの違い:

### 実務への示唆
- Mutexを使うべき場面:
- Atomic操作を使うべき場面:
```

---

## 課題4: PythonのGILを体感する

### 目的
GILによってマルチスレッドが効かないことを確認し、multiprocessingで解決する。

### 環境構築

```python
# gil_test.py
import time
import threading
import multiprocessing

def cpu_bound(n):
    count = 0
    for i in range(n):
        count += i ** 2
    return count

def test_single_thread():
    start = time.time()
    cpu_bound(10_000_000)
    print(f"Single thread: {time.time() - start:.2f}s")

def test_multi_thread():
    start = time.time()
    threads = [threading.Thread(target=cpu_bound, args=(10_000_000,)) for _ in range(4)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    print(f"Multi thread (4 threads): {time.time() - start:.2f}s")

def test_multi_process():
    start = time.time()
    with multiprocessing.Pool(4) as pool:
        pool.map(cpu_bound, [10_000_000] * 4)
    print(f"Multi process (4 processes): {time.time() - start:.2f}s")

if __name__ == "__main__":
    test_single_thread()
    test_multi_thread()
    test_multi_process()
```

### タスク

#### Step 1: 実行

```bash
python gil_test.py
```

**期待される結果（4コアCPU）**:
```
Single thread: 1.50s
Multi thread (4 threads): 1.48s  ← ほぼ変わらない
Multi process (4 processes): 0.40s  ← 約4倍高速
```

#### Step 2: CPUコア使用率を確認

```bash
# 別ターミナルで htop または top を起動
htop

# Python実行中のCPU使用率を観察
# Multi-thread: 1コアのみ100%
# Multi-process: 4コア全て100%
```

### 実験レポート

```markdown
## GIL実験レポート

### 実験結果
| 実行方式 | 実行時間 | CPU使用率 |
|---------|---------|---------|
| Single thread | s | コア |
| Multi thread | s | コア |
| Multi process | s | コア |

### 考察
- GILがある場合の制約:
- multiprocessingのオーバーヘッド:

### 実務への示唆
- Pythonでマルチスレッドを使うべき場面:
- multiprocessingを使うべき場面:
- 別言語（Go, Rust）に移行すべき場面:
```

---

## 成果物

各課題で以下のファイルを作成してください。

```
hands_on_results/
├── task1_event_loop_report.md
├── task2_connection_pool_report.md
├── task3_race_condition_report.md
└── task4_gil_report.md
```

**評価ポイント**
- 定量的なデータ（実行時間、CPU使用率、接続数）
- 「なぜそうなるか」の技術的説明
- 実務での判断基準
