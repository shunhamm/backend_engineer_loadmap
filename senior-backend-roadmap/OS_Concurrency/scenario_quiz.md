# OS & Concurrency - ケーススタディ

## シナリオ1: Node.jsのパフォーマンス劣化

### 状況
Node.js（Express）で構築したREST APIサーバーで、画像処理のエンドポイントを追加しました。

**API仕様**
```javascript
// POST /api/image/resize
app.post('/api/image/resize', (req, res) => {
  const imageBuffer = req.body.image;

  // Sharp (libvips) で画像リサイズ
  sharp(imageBuffer)
    .resize(800, 600)
    .toBuffer((err, resizedBuffer) => {
      res.send(resizedBuffer);
    });
});
```

**負荷テスト結果**
```
# 画像リサイズAPIのみ
wrk -t4 -c100 -d30s http://localhost:3000/api/image/resize
Requests/sec: 50

# 軽量なAPIも同時に実行
# GET /api/health (単純なJSON返却)
Requests/sec: 5  ← 通常は10000 req/s
```

画像リサイズAPIが動いている間、他のすべてのAPIが遅くなっています。

### 設問

1. **なぜ画像リサイズ処理が、他のAPIのパフォーマンスに影響を与えるのか、Node.jsのイベントループの仕組みを踏まえて説明してください。**

2. **`sharp`ライブラリは内部的にC++のlibvipsを使用しており、Node.jsのWorker Threadsで動作します。それでもなぜブロッキングが発生するのでしょうか？**

3. **この問題を解決するために、以下の施策をそれぞれ評価してください。**
   - Cluster Mode（マルチプロセス）で起動
   - 画像処理を別マイクロサービスに分離
   - Redis Queueでバックグラウンドジョブ化
   - AWS Lambda（サーバーレス）にオフロード

---

## シナリオ2: データベース接続プールの枯渇

### 状況
Python（FastAPI）とPostgreSQLで構築したAPIサーバーで、突然「接続できない」エラーが多発しています。

**構成**
```python
# データベース接続プール設定
DATABASE_URL = "postgresql://user:pass@db:5432/mydb"
engine = create_engine(DATABASE_URL, pool_size=10, max_overflow=20)
```

**エラーログ**
```
sqlalchemy.exc.TimeoutError: QueuePool limit of size 10 overflow 20 reached
```

**調査結果**
```sql
-- PostgreSQL側の接続数確認
SELECT count(*) FROM pg_stat_activity WHERE datname = 'mydb';
-- 結果: 30 (= pool_size + max_overflow)

-- 実行中のクエリ
SELECT pid, state, wait_event_type, query
FROM pg_stat_activity
WHERE state != 'idle';
-- 結果: 25個のクエリが "active" 状態で wait_event_type = "Lock"
```

**問題のAPIエンドポイント**
```python
@app.get("/api/stats")
async def get_stats():
    with SessionLocal() as db:
        # 重いクエリ（10秒かかる）
        result1 = db.execute("SELECT count(*) FROM large_table")

        # 別のクエリ
        result2 = db.execute("SELECT * FROM users WHERE id = 1")

        return {"stats": result1, "user": result2}
    # ← ここで接続が解放される
```

このエンドポイントが同時に30リクエスト来ると、接続プールが枯渇します。

### 設問

1. **なぜ `pool_size=10, max_overflow=20` の設定で、30接続が同時に使われてしまうのか説明してください。**

2. **25個のクエリが "Lock" で待機している原因として、どのようなロック競合が考えられますか？具体的なシナリオを2つ挙げてください。**

3. **この問題を解決するために、以下の施策の優先順位を決め、それぞれの効果を説明してください。**
   - `pool_size` を50に増やす
   - クエリを最適化（インデックス追加、N+1削減）
   - 読み取り専用レプリカにクエリを分散
   - Connection Poolのタイムアウトを短くする（30秒→5秒）

---

## シナリオ3: マルチスレッドのデータ競合

### 状況
Javaで構築したリアルタイムカウンターサービスで、カウント値が不正確になる問題が発生しています。

**コード**
```java
public class CounterService {
    private int counter = 0;

    public void increment() {
        counter = counter + 1;  // ← スレッドセーフではない
    }

    public int getCounter() {
        return counter;
    }
}

// 100スレッドで同時に1000回ずつインクリメント
ExecutorService executor = Executors.newFixedThreadPool(100);
for (int i = 0; i < 100; i++) {
    executor.submit(() -> {
        for (int j = 0; j < 1000; j++) {
            counterService.increment();
        }
    });
}
executor.shutdown();
executor.awaitTermination(1, TimeUnit.MINUTES);

System.out.println("Expected: 100000");
System.out.println("Actual: " + counterService.getCounter());
```

**実行結果**
```
Expected: 100000
Actual: 87324  ← 実行ごとに異なる値
```

### 設問

1. **なぜ期待値の100000ではなく、87324のような不正確な値になるのか、CPU命令レベルで説明してください。**
   - ヒント: `counter = counter + 1` は以下の3ステップで実行される
     1. メモリから`counter`の値を読み込む（LOAD）
     2. 1を加算（ADD）
     3. メモリに書き戻す（STORE）

2. **この問題を解決するために、以下の方法をそれぞれ評価してください。**
   - `synchronized` キーワードを使う
   - `AtomicInteger` を使う
   - `ReentrantLock` を使う
   - `volatile` キーワードを使う

3. **パフォーマンスとスレッドセーフのトレードオフを考慮した場合、どの方法が最適ですか？理由も含めて答えてください。**

---

## シナリオ4: Go言語のgoroutineリーク

### 状況
Go言語で構築したAPIサーバーで、時間経過とともにメモリ使用量が増加し続け、24時間後にOOMKillerでプロセスが強制終了されます。

**コード**
```go
// API: 外部APIを呼び出してレスポンスを返す
func fetchData(url string) (string, error) {
    resp, err := http.Get(url)
    if err != nil {
        return "", err
    }
    defer resp.Body.Close()

    body, _ := io.ReadAll(resp.Body)
    return string(body), nil
}

// エンドポイント: タイムアウト付きで外部APIを呼び出す
func handler(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
    defer cancel()

    resultChan := make(chan string)

    go func() {
        data, _ := fetchData("https://slow-api.example.com")
        resultChan <- data
    }()

    select {
    case result := <-resultChan:
        w.Write([]byte(result))
    case <-ctx.Done():
        w.WriteHeader(http.StatusRequestTimeout)
        w.Write([]byte("Timeout"))
    }
}
```

**調査結果**
```bash
# goroutineの数を確認
curl http://localhost:6060/debug/pprof/goroutine?debug=1
# 起動直後: 10 goroutines
# 1時間後: 5000 goroutines
# 24時間後: 100000 goroutines
```

### 設問

1. **なぜgoroutineがリーク（増え続ける）しているのか、上記コードの問題点を指摘してください。**

2. **タイムアウトした場合、`fetchData()`の処理はどうなりますか？キャンセルされますか、それとも完了まで実行され続けますか？**

3. **この問題を解決するために、どのようにコードを修正すべきですか？具体的な修正コードを示してください。**

---

## シナリオ5: PythonのGILによるパフォーマンス低下

### 状況
Python（Flask）で構築したAPIサーバーで、CPUバウンドな処理を並列化しようとしましたが、期待通りのパフォーマンスが出ません。

**コード**
```python
import time
import threading

def cpu_heavy_task(n):
    """CPUバウンドな処理（素数判定）"""
    count = 0
    for i in range(2, n):
        is_prime = True
        for j in range(2, int(i ** 0.5) + 1):
            if i % j == 0:
                is_prime = False
                break
        if is_prime:
            count += 1
    return count

# シングルスレッド
start = time.time()
result = cpu_heavy_task(100000)
print(f"Single thread: {time.time() - start:.2f}s")

# マルチスレッド（4スレッド）
start = time.time()
threads = []
for _ in range(4):
    t = threading.Thread(target=cpu_heavy_task, args=(25000,))
    t.start()
    threads.append(t)

for t in threads:
    t.join()
print(f"Multi thread: {time.time() - start:.2f}s")
```

**実行結果（4コアCPU）**
```
Single thread: 5.32s
Multi thread: 5.28s  ← ほぼ変わらない
```

### 設問

1. **なぜPythonのマルチスレッドでは、CPUバウンドな処理が高速化されないのか、GIL（Global Interpreter Lock）の仕組みを説明してください。**

2. **以下の方法でパフォーマンスを改善する場合、それぞれの期待される実行時間と制約を答えてください。**
   - `multiprocessing` モジュールを使う（プロセス分離）
   - Cython（C拡張）でGILを解放
   - PyPy（JITコンパイラ）を使う
   - Rustで実装してPyO3でPythonバインディング

3. **実務で「Pythonは遅い」と言われる原因の多くがGILです。どのような場合にPythonを使い、どのような場合に別言語（Go, Rust）に移行すべきですか？判断基準を示してください。**

---

## シナリオ6: スタックオーバーフローによるクラッシュ

### 状況
Node.jsでディレクトリ内のファイルを再帰的にスキャンする処理を実装しましたが、大量のファイルがある環境でクラッシュします。

**コード**
```javascript
const fs = require('fs');
const path = require('path');

function scanDirectory(dirPath) {
  const files = fs.readdirSync(dirPath);

  const result = [];
  files.forEach(file => {
    const fullPath = path.join(dirPath, file);
    const stat = fs.statSync(fullPath);

    if (stat.isDirectory()) {
      result.push(...scanDirectory(fullPath));  // 再帰呼び出し
    } else {
      result.push(fullPath);
    }
  });

  return result;
}

// 実行
const allFiles = scanDirectory('/home/user/Documents');
console.log(`Total files: ${allFiles.length}`);
```

**エラー**
```
RangeError: Maximum call stack size exceeded
```

**環境**
```bash
# ディレクトリ構造
/home/user/Documents
  ├── project1/
  │   ├── node_modules/ (50000 files)
  │   └── src/
  ├── project2/
  │   ├── node_modules/ (60000 files)
  ...
```

### 設問

1. **なぜスタックオーバーフローが発生するのか、スタック領域とヒープ領域の違いを踏まえて説明してください。**

2. **この問題を解決するために、再帰をイテレーション（ループ）に書き換えてください。**
   - ヒント: スタック（配列）を使ってディレクトリを管理

3. **非同期処理（`fs.promises`）に書き換えた場合、スタックオーバーフローは発生しますか？理由も含めて答えてください。**

---

## 解答のヒント

各シナリオの解答では、以下の観点を含めて記述してください。

1. **根本原因**: OSの仕組み、メモリ管理、スレッドモデルから説明
2. **トレードオフ**: 各解決策のメリット・デメリット
3. **定量的な効果**: 可能な限り数値で示す
4. **実務での判断基準**: どの状況でどの手法を選ぶべきか

記述式で深く考えることで、「暗記」ではなく「理解」を目指します。
