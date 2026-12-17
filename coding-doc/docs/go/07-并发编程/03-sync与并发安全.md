# 7.3 sync 与并发安全

多个 goroutine 同时读写同一个变量、且没有任何保护时，会产生**数据竞争（data race）**：比如 1000 个 goroutine 并发执行 `counter++`，最终结果可能只有 903——因为 `++` 实际是“读 → 加 1 → 写回”三步，互相覆盖了。

## 选型表：保护共享数据用哪个？

| 工具 | 适用场景 |
| --- | --- |
| `sync.Mutex` | **最常用**：保护结构体里的字段或普通 `map` |
| `sync.RWMutex` | 读远多于写时，允许多个读并发（`RLock`/`RUnlock`），写独占（`Lock`/`Unlock`） |
| `sync.Once` | 保证初始化逻辑（如加载配置）无论多少 goroutine 调用**只执行一次** |
| `sync/atomic`（如 `atomic.Int64`） | 只保护单个数字或布尔标志，比锁更轻量 |
| `channel`（见 7.2） | 在 goroutine 之间**传递数据或任务** |
| `sync.WaitGroup`（见 7.1） | **等待一组任务**全部完成 |

## 1. `sync.Mutex` 互斥锁

惯用写法：**把锁和数据放进同一个结构体，方法用指针接收者，`Lock()` 后下一行立刻 `defer Unlock()`**：

```go
package main

import (
	"fmt"
	"sync"
)

type SafeCounter struct {
	mu    sync.Mutex
	count int
}

func (c *SafeCounter) Inc() {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.count++
}

func (c *SafeCounter) Value() int {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.count
}

func main() {
	var c SafeCounter
	var wg sync.WaitGroup

	for range 1000 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			c.Inc()
		}()
	}

	wg.Wait()
	fmt.Println("counter:", c.Value())
}
```

预期输出（每次都稳定）：

```text
counter: 1000
```

## 2. `sync.RWMutex` 读写锁

读多写少时用 `RLock`/`RUnlock` 保护读、用 `Lock`/`Unlock` 保护写，多个读操作不会互相挡住。并发保护普通 `map` 时尤其常用：

```go
type SafeCache struct {
	mu   sync.RWMutex
	data map[string]string
}

func (c *SafeCache) Set(k, v string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.data[k] = v
}

func (c *SafeCache) Get(k string) string {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return c.data[k]
}
```

## 3. `sync.Once` 与 `atomic.Int64`

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

var (
	once   sync.Once
	config string
)

func loadConfig() string {
	once.Do(func() {
		config = "prod-db"
		fmt.Println("加载配置（只会打印一次）")
	})
	return config
}

func main() {
	var hits atomic.Int64 // Go 1.19+ 原子整数
	var wg sync.WaitGroup

	for range 5 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			_ = loadConfig()
			hits.Add(1)
		}()
	}
	wg.Wait()
	fmt.Println("config:", config, "hits:", hits.Load())
}
```

预期输出：

```text
加载配置（只会打印一次）
config: prod-db hits: 5
```

> 另了解：`sync.Map` 适合键稳定、读多写少的并发 map；`sync.Pool` 是临时对象复用池（对象随时可能被 GC 回收）。

## 竞态检测器：`-race`

在装有 C 编译器（`gcc`）的环境（Linux / macOS 或装了 MinGW 的 Windows）里，建议用 `go run -race .` 或 `go test -race ./...` 自动排查数据竞争。

## 常见错误速查

| 错误写法 | 现象 / 报错 | 改法 |
| --- | --- | --- |
| 含 `Mutex` 的结构体按值传参 | 复制出两把锁，完全失效（`go vet` 会报 `passes lock by value`） | 含锁结构体一律传指针 `*T` |
| 忘记 `Unlock()` 再次 `Lock()` | 死锁 `sync.Mutex.Lock` | `Lock()` 后立刻写 `defer mu.Unlock()` |
| 多个 goroutine 并发写普通 `map` | **不可 recover 的致命错误**：`fatal error: concurrent map writes` | 加 `Mutex` / `RWMutex` 保护 |

## 本节小结

- 无保护并发读写会产生数据竞争；有 `gcc` 的环境可用 `-race` 检测；
- `sync.Mutex` 放进结构体 + 指针接收者 + `defer mu.Unlock()` 是标准模板；
- 读多写少用 `RWMutex`，单次初始化用 `Once`，简单计数用 `atomic.Int64`；
- 绝不复制含锁结构体；普通 `map` 并发读写必须加锁。
