# 5.3 sync 与并发安全

> 一句话：学会识别数据竞争，并用 `sync.Mutex`、`RWMutex`、`WaitGroup`、`Once` 和 `atomic` 安全地保护共享数据。

## 知识点 1：数据竞争

多个 goroutine 同时读写同一个变量、且没有任何保护，就会发生**数据竞争（data race）**。下面的程序开了 1000 个 goroutine 各做一次 `counter++`，结果却往往小于 1000：

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	counter := 0
	var wg sync.WaitGroup

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counter++ // 多个 goroutine 同时读写，存在数据竞争
		}()
	}

	wg.Wait()
	fmt.Println("counter:", counter)
}
```

连续运行 5 次的结果（每次都不同）：

```text
counter: 903
counter: 976
counter: 975
counter: 996
counter: 990
```

原因是 `counter++` 并非一步完成，而是“读取 → 加 1 → 写回”三步；两个 goroutine 同时读到旧值再各自写回，就会互相覆盖，丢失一次计数。

:::tip
Go 提供竞态检测器 `go run -race main.go`（或 `go test -race`），需要启用 CGO 并安装 C 编译器 `gcc`。在当前这台未安装 `gcc` 的 Windows 环境下直接运行会报错：`cgo: C compiler "gcc" not found: exec: "gcc": executable file not found in %PATH%`。装好 `gcc`（或使用 Linux/macOS 环境）后，写完并发代码建议都用 `-race` 跑一遍。
:::

## 知识点 2：sync.Mutex 互斥锁

`sync.Mutex`（互斥锁）保证同一时刻只有一个 goroutine 进入 `Lock()` 和 `Unlock()` 之间的代码（称为**临界区**）。惯用写法是把锁和数据放进同一个结构体，方法使用指针接收者，并在 `Lock()` 下一行立刻写 `defer mu.Unlock()`。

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
	defer c.mu.Unlock() // 函数结束时一定解锁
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

	for i := 0; i < 1000; i++ {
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

运行结果（每次都稳定）：

```text
counter: 1000
```

## 知识点 3：sync.RWMutex 读写锁

读多写少时可用 `sync.RWMutex`：多个 goroutine 可以同时持有读锁（`RLock`/`RUnlock`），写锁（`Lock`/`Unlock`）则独占访问。

```go
package main

import (
	"fmt"
	"sync"
)

type SafeCache struct {
	mu   sync.RWMutex
	data map[string]string
}

func (c *SafeCache) Set(k, v string) {
	c.mu.Lock() // 写锁：独占访问
	defer c.mu.Unlock()
	c.data[k] = v
}

func (c *SafeCache) Get(k string) string {
	c.mu.RLock() // 读锁：多个 goroutine 可同时读
	defer c.mu.RUnlock()
	return c.data[k]
}

func main() {
	cache := &SafeCache{data: make(map[string]string)}
	cache.Set("lang", "Go")

	var wg sync.WaitGroup
	out := make([]string, 3)
	for i := 0; i < 3; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			out[i] = cache.Get("lang")
		}()
	}
	wg.Wait()
	fmt.Println(out)
}
```

运行结果：

```text
[Go Go Go]
```

## 知识点 4：sync.WaitGroup 等待一组任务

`sync.WaitGroup` 用来等一组 goroutine 全部结束：`go` 之前 `Add(1)`，任务内 `defer Done()`，主流程 `Wait()`（详见 5.1）。

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	results := make([]int, 3)

	for i := 0; i < 3; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			results[i] = (i + 1) * (i + 1)
		}()
	}

	wg.Wait()
	fmt.Println(results)
}
```

运行结果：

```text
[1 4 9]
```

Go 1.25+ 也可以用 `wg.Go(func() { ... })` 简化 `Add(1)` + `go` + `defer Done()`。

## 知识点 5：sync.Once 只执行一次

`once.Do(f)` 保证无论多少 goroutine 同时调用，`f` 只执行一次，其余 goroutine 会等它跑完再继续。适合加载配置、初始化全局资源等场景。

```go
package main

import (
	"fmt"
	"sync"
)

var (
	once   sync.Once
	config string
)

func getConfig() string {
	once.Do(func() {
		config = "prod-db"
		fmt.Println("加载配置") // 只执行一次
	})
	return config
}

func main() {
	var wg sync.WaitGroup
	got := make([]string, 5)

	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			got[i] = getConfig()
		}()
	}

	wg.Wait()
	fmt.Println(got)
}
```

运行结果：

```text
加载配置
[prod-db prod-db prod-db prod-db prod-db]
```

## 知识点 6：sync/atomic 与其他常用工具

只保护单个整数或布尔标志时，用 `sync/atomic` 包里的原子类型（如 Go 1.19+ 的 `atomic.Int64`）比锁更轻量：

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var counter atomic.Int64 // Go 1.19+ 提供的原子整数类型
	var wg sync.WaitGroup

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counter.Add(1) // 原子加 1，无需加锁
		}()
	}

	wg.Wait()
	fmt.Println("counter:", counter.Load())
}
```

运行结果：

```text
counter: 1000
```

`sync` 包里另外两个了解即可的工具：

- `sync.Map`：自带并发安全的 map，适合读多写少、键相对稳定的场景；一般场景用普通 map 配 `Mutex`/`RWMutex` 更直观且有类型安全。
- `sync.Pool`：临时对象复用池，用于减少频繁分配和 GC 压力，注意里面的对象随时可能被回收。

选型经验：保护共享状态用 `Mutex`/`atomic`，传递数据或任务用 `channel`（5.2），等一组任务结束用 `WaitGroup`。

## 常见错误

**1. 复制 Mutex（含锁结构体按值传递）**

```go
package main

import (
	"fmt"
	"sync"
)

type Counter struct {
	mu    sync.Mutex
	count int
}

func inc(c Counter) { // 按值传递，复制了一把新锁
	c.mu.Lock()
	defer c.mu.Unlock()
	c.count++
}

func main() {
	var c Counter
	inc(c)
	fmt.Println(c.count)
}
```

`go vet` 会直接报警（复制后两把锁各锁各的，完全失效）：

```text
inc passes lock by value: command-line-arguments.Counter contains sync.Mutex
call of inc copies lock value: command-line-arguments.Counter contains sync.Mutex
```

✅ 含锁结构体一律传指针 `func inc(c *Counter)`，方法也用指针接收者。

**2. 忘记调用 Unlock 导致死锁**

```go
package main

import "sync"

func main() {
	var mu sync.Mutex
	mu.Lock()
	// 忘记调用 mu.Unlock()
	mu.Lock() // 再次加锁，永久阻塞
}
```

```text
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [sync.Mutex.Lock]:
```

✅ `Lock()` 下一行紧跟 `defer mu.Unlock()`，避免提前 `return` 或 `panic` 漏解锁。

**3. 并发写普通 map**

```go
package main

import "sync"

func main() {
	m := make(map[int]int)
	var wg sync.WaitGroup

	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for j := 0; j < 100; j++ {
				m[j] = j // 并发写普通 map
			}
		}()
	}
	wg.Wait()
}
```

```text
fatal error: concurrent map writes
```

注意这是不可 `recover` 的致命错误，程序会直接退出。✅ 并发读写普通 map 必须加 `Mutex`/`RWMutex`，或改由单个 goroutine 独占操作。

## 小结

- 并发无保护读写同一变量会产生数据竞争，结果随机且难以复现；装有 `gcc` 的环境可用 `go run -race` 检测
- `sync.Mutex` 保护临界区，推荐和被保护数据放进同一结构体，并用 `defer mu.Unlock()`
- 读多写少可用 `sync.RWMutex`；只执行一次用 `sync.Once`；简单计数用 `atomic.Int64`
- 含锁结构体一律传指针，不要复制 Mutex
- 普通 `map` 不是并发安全的，并发写会触发 `fatal error: concurrent map writes`

## 练习

1. 用 `sync.Mutex` 保护一个 `map[int]int`，启动 10 个 goroutine 分别写入 `m[i] = i * i`（`i` 从 1 到 10），等待完成后打印元素个数和所有值的总和（`10`、`385`）。
2. 用 `atomic.Int64` 启动 10 个 goroutine 分别累加 `1` 到 `10`，打印总和（`55`）。

<details>
<summary>参考答案</summary>

练习 1：

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var mu sync.Mutex
	m := make(map[int]int)
	var wg sync.WaitGroup

	for i := 1; i <= 10; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			mu.Lock()
			defer mu.Unlock()
			m[i] = i * i
		}()
	}
	wg.Wait()

	sum := 0
	for _, v := range m {
		sum += v
	}
	fmt.Println("数量：", len(m), "总和：", sum)
}
```

练习 2：

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var total atomic.Int64
	var wg sync.WaitGroup

	for i := 1; i <= 10; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			total.Add(int64(i))
		}()
	}
	wg.Wait()
	fmt.Println("总和：", total.Load())
}
```

</details>
