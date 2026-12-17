# 7.1 goroutine：轻量级并发

在函数调用前加一个 **`go`** 关键字，就会在一个新的 **goroutine**（Go 的轻量级并发单元，初始仅约 2KB 内存）里异步执行，当前代码**不等它**，继续往下跑。

## 1. 最常见坑：`main` 退出会直接杀掉所有 goroutine

`main()` 本身就跑在主 goroutine 里，它一返回整个进程就结束，不管其他 goroutine 做没做完：

```go
package main

import "fmt"

func main() {
	go fmt.Println("来自 goroutine") // 大概率来不及打印
	fmt.Println("main 结束")
}
```

不要用 `time.Sleep` 硬等（睡短了没完，睡长了浪费）——用 **`sync.WaitGroup`**。

## 2. 用 `sync.WaitGroup` 等所有任务结束

`WaitGroup` 就是一个计数器，三步固定搭配：

```mermaid
flowchart LR
    A["go 之前<br/>wg.Add(1)"] --> B["goroutine 内<br/>defer wg.Done()"]
    B --> C["主流程<br/>wg.Wait() 阻塞等归零"]
```

```go
package main

import (
	"fmt"
	"sync"
)

func square(i int, out []int, wg *sync.WaitGroup) {
	defer wg.Done() // 结束时计数 -1
	out[i] = i * i  // 每个 goroutine 只写自己的下标，互不干扰
}

func main() {
	var wg sync.WaitGroup
	squares := make([]int, 5)

	for i := 0; i < 5; i++ {
		wg.Add(1) // 必须在 go 之前调用！
		go square(i, squares, &wg)
	}

	wg.Wait() // 等计数归零
	fmt.Println(squares)
}
```

预期输出（确定）：

```text
[0 1 4 9 16]
```

> **Go 1.25+** 可直接写 `wg.Go(func() { ... })`，省掉 `Add(1)` 和 `defer Done()`。

## 3. 执行顺序不确定 & 循环变量规则

- 多个 goroutine 谁先完成由调度器决定，**不能依赖打印顺序**；要确定结果顺序，就各自写进切片对应位置或用 7.2 的 channel 汇总。
- **循环变量（Go 1.22+）**：只要 `go.mod` 里的版本是 `go 1.22` 及以上，`for` 每一轮都有独立的 `i`，闭包直接用 `i` 是安全的；若接手 `go 1.21` 或更老的项目，请把 `i` 当参数传入：`go func(n int) { ... }(i)`。

## 4. 并发不等于并行（了解）

- **并发**：同一时间段交替处理多任务；**并行**：同一时刻在多个 CPU 核上真正同时跑。
- `GOMAXPROCS` 控制同时跑 Go 代码的最大核数，默认等于机器 CPU 核数（`runtime.GOMAXPROCS(0)` 可查），一般不用改。

## 常见错误速查

| 错误写法 | 现象 / 报错 | 改法 |
| --- | --- | --- |
| `WaitGroup` 按值传参 `func w(wg sync.WaitGroup)` | 死锁 `all goroutines are asleep - deadlock!` | 一律传指针 `*sync.WaitGroup` |
| 把 `wg.Add(1)` 写进 goroutine 内部 | `Wait()` 可能抢先放行，任务没跑完就退出 | `Add(1)` 必须放在 `go` 之前 |
| goroutine 里发生 `panic` | `main` 里的 `recover` 接不住，整个程序崩溃 | 需要兜底就在该 goroutine 自己里面 `defer` + `recover()` |

## 本节小结

- `go f()` 启动 goroutine，`main` 退出会终止所有未完成的 goroutine；
- 等待一组任务用 `sync.WaitGroup`：`Add(1)` → `go` → `defer Done()` → `Wait()`，**必须传指针**；
- 顺序不确定；`go.mod` 在 `1.22+` 时循环变量每轮独立。
