# 7.2 channel 通道

**channel（通道）**是 goroutine 之间安全传递数据的管道，体现 Go 的核心理念：“**不要通过共享内存来通信，而要通过通信来共享内存**”。

## 1. 创建、收发与两种模式

- 创建：`make(chan T)`（`var ch chan T` 是 `nil` 通道，发收都会死锁）；
- 发送：`ch <- v`（箭头指向通道）；接收：`v := <-ch`（箭头从通道出来）。

| 类型 | 写法 | 阻塞行为 |
| --- | --- | --- |
| **无缓冲通道** | `make(chan T)` | 发送方和接收方必须**同时就绪**，完成一次同步交接 |
| **缓冲通道** | `make(chan T, n)` | 先进先出队列；缓冲区**满**时发阻塞，**空**时收阻塞 |

```mermaid
flowchart LR
    G1["goroutine A<br/>ch <- data"] --> Ch["channel 管道"]
    Ch --> G2["goroutine B<br/>data := <-ch"]
```

```go
package main

import "fmt"

func main() {
	ch := make(chan string) // 无缓冲通道

	go func() {
		ch <- "你好，channel"
	}()

	msg := <-ch // 阻塞直到收到数据，顺便完成同步
	fmt.Println("收到:", msg)
}
```

预期输出：

```text
收到: 你好，channel
```

## 2. `close`、`for range` 与 `v, ok`

- `close(ch)` 表示“没有更多数据了”，**只能由发送方调用一次**；
- `for v := range ch` 持续接收，通道关闭且取空后自动结束；
- `v, ok := <-ch`：取空且已关闭时立刻返回零值和 `ok == false`。

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)

	go func() {
		for i := 1; i <= 3; i++ {
			ch <- i
		}
		close(ch) // 发送方发完关闭
	}()

	for v := range ch {
		fmt.Print(v, " ")
	}
	v, ok := <-ch
	fmt.Printf("\n关闭后: %d %t\n", v, ok)
}
```

预期输出：

```text
1 2 3 
关闭后: 0 false
```

## 3. 单向通道（限制函数参数方向）

- `chan<- T`：只能发送；`<-chan T`：只能接收。
- 把双向通道传给单向参数时自动转换，误操作直接变成编译错误（如 `func produce(out chan<- int)`、`func consume(in <-chan int)`）。

## 4. `select` 多路监听与超时

`select` 同时监听多个 channel，哪个先就绪就跑哪个分支；加 `default` 变非阻塞；配合 `time.After` 实现单次超时：

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	ch := make(chan string)

	go func() {
		time.Sleep(200 * time.Millisecond) // 模拟慢操作
		ch <- "结果"
	}()

	select {
	case res := <-ch:
		fmt.Println("拿到:", res)
	case <-time.After(50 * time.Millisecond):
		fmt.Println("超时了")
	}
}
```

预期输出：

```text
超时了
```

## 5. 实战模板：工作池（Worker Pool）

固定开 3 个 worker 并发消费 `jobs`，通过 `results` 汇总结果：

```go
package main

import (
	"fmt"
	"slices"
	"sync"
)

func worker(jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
	defer wg.Done()
	for j := range jobs {
		results <- j * 2
	}
}

func main() {
	jobs := make(chan int, 6)
	results := make(chan int, 6)
	var wg sync.WaitGroup

	for range 3 {
		wg.Add(1)
		go worker(jobs, results, &wg)
	}
	for j := 1; j <= 6; j++ {
		jobs <- j
	}
	close(jobs)

	wg.Wait()
	close(results)

	var out []int
	for r := range results {
		out = append(out, r)
	}
	slices.Sort(out)
	fmt.Println(out)
}
```

预期输出：

```text
[2 4 6 8 10 12]
```

## 常见报错速查

| 错误写法 | 现象 / 报错 | 改法 |
| --- | --- | --- |
| 同一个 goroutine 里对无缓冲通道先发后收 | 死锁 `all goroutines are asleep - deadlock!` | 收发分属不同 goroutine，或改用缓冲通道 |
| `for range` 一个永远没 `close` 的通道 | 死锁 | 发送方发完记得 `close(ch)` |
| 向已关闭通道发数据 / 重复 `close` | `panic: send on closed channel` / `close of closed channel` | 仅由发送方在结束时 `close` 一次 |
| `var ch chan int; ch <- 1` | 死锁（nil channel） | 先 `make(chan int)` |

## 本节小结

- 无缓冲同步交接，缓冲队列先进先出；
- 仅由发送方 `close(ch)` 一次；接收方用 `for range` 或 `v, ok := <-ch`；
- 参数尽量标明单向通道 `chan<- T` / `<-chan T`；
- `select` 多路监听，`default` 非阻塞，`time.After` 做超时。
