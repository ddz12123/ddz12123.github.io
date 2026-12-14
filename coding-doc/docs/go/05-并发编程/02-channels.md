# 5.2 channel 通道

> 一句话：学会用 channel 在 goroutine 之间传递数据、关闭通道，并用 `select` 处理多路通信和超时。

## 知识点 1：创建与收发

channel（通道）是 goroutine 之间传递数据的管道，遵循“不要通过共享内存来通信，而要通过通信来共享内存”。

- 创建：`make(chan T)`，`T` 是数据元素类型，通道是强类型的
- 发送：`ch <- v`（箭头指向通道，把 `v` 放进去）
- 接收：`v := <-ch`（箭头从通道出来，取出值）
- 只声明不创建（`var ch chan int`）得到 `nil` 通道，必须用 `make`

```go
package main

import "fmt"

func main() {
	ch := make(chan string) // 创建无缓冲通道

	go func() {
		ch <- "你好，channel" // 发送数据
	}()

	msg := <-ch // 阻塞等待并接收数据
	fmt.Println("收到：", msg)
}
```

运行结果：

```text
收到： 你好，channel
```

这里不需要 `WaitGroup`：`<-ch` 会一直等到数据到来，顺带完成了同步。

## 知识点 2：无缓冲 vs 缓冲通道

- **无缓冲通道**（`make(chan T)`）：发送方和接收方必须同时就绪，谁先到谁阻塞等待配对，完成一次同步交接。
- **缓冲通道**（`make(chan T, n)`）：内部能先存 `n` 个值；没满时发送不阻塞，非空时接收不阻塞，满或空时仍会阻塞，顺序**先进先出**。

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 2) // 容量为 2 的缓冲通道

	ch <- 10 // 不阻塞（缓冲区 1/2）
	ch <- 20 // 不阻塞（缓冲区 2/2，已满）
	fmt.Println("len:", len(ch), "cap:", cap(ch))

	fmt.Println(<-ch) // 先进先出，先取出 10
	fmt.Println(<-ch) // 再取出 20
}
```

运行结果：

```text
len: 2 cap: 2
10
20
```

## 知识点 3：close、for range 与 v, ok

- `close(ch)`：表示“没有更多数据了”，**只能由发送方调用一次**
- `for v := range ch`：持续接收，通道关闭且取空后循环自动结束
- `v, ok := <-ch`：取空且已关闭时立即返回元素零值和 `ok == false`（缓冲里还有值时先按序取完）

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)

	go func() {
		for i := 1; i <= 3; i++ {
			ch <- i
		}
		close(ch) // 发送完毕，关闭通道
	}()

	for v := range ch { // 通道关闭且取空后自动结束
		fmt.Println("收到：", v)
	}

	v, ok := <-ch // 继续接收不会阻塞，直接返回零值和 false
	fmt.Println("关闭后：", v, ok)
}
```

运行结果：

```text
收到： 1
收到： 2
收到： 3
关闭后： 0 false
```

:::note
不 `close` 不会泄漏内存（通道会被垃圾回收）；只有接收方需要知道“数据发完了”时才必须关闭。
:::

## 知识点 4：单向通道

函数参数可以用单向通道限制读写方向，把误用提前变成编译错误：

- `chan<- T`：只写通道，只能发送
- `<-chan T`：只读通道，只能接收

双向通道传给单向参数时会自动转换。

```go
package main

import "fmt"

func produce(out chan<- int) { // 只能发送
	for i := 1; i <= 3; i++ {
		out <- i * 10
	}
	close(out)
}

func consume(in <-chan int) int { // 只能接收
	sum := 0
	for v := range in {
		sum += v
	}
	return sum
}

func main() {
	ch := make(chan int) // 双向通道可自动转成单向参数
	go produce(ch)
	fmt.Println("总和：", consume(ch))
}
```

运行结果：

```text
总和： 60
```

## 知识点 5：select 多路复用

`select` 同时监听多个通道，哪个先就绪就执行哪个分支（每次只执行一个，持续监听要包在 `for` 里）。

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	ch1 := make(chan string)
	ch2 := make(chan string)

	go func() {
		time.Sleep(20 * time.Millisecond)
		ch1 <- "来自 ch1"
	}()
	go func() {
		time.Sleep(120 * time.Millisecond)
		ch2 <- "来自 ch2"
	}()

	for i := 0; i < 2; i++ {
		select {
		case msg := <-ch1:
			fmt.Println(msg)
		case msg := <-ch2:
			fmt.Println(msg)
		}
	}
}
```

运行结果（按就绪先后；若机器负载高，两行顺序可能交换）：

```text
来自 ch1
来自 ch2
```

加上 `default` 分支可以**非阻塞**尝试收发，通道没就绪就立刻走 `default`：

```go
package main

import "fmt"

func main() {
	ch := make(chan string)

	select {
	case msg := <-ch:
		fmt.Println("收到：", msg)
	default:
		fmt.Println("暂时没有数据，先忙别的")
	}
}
```

运行结果：

```text
暂时没有数据，先忙别的
```

搭配 `time.After(d)`（`d` 时长后自动发出一个值）可以实现**超时控制**：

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
		fmt.Println("拿到：", res)
	case <-time.After(50 * time.Millisecond):
		fmt.Println("超时了")
	}
}
```

运行结果：

```text
超时了
```

## 知识点 6：综合示例——工作池（Worker Pool）

把固定数量的 worker、`jobs` / `results` 两个单向通道参数和 `WaitGroup` 串起来：

```go
package main

import (
	"fmt"
	"slices"
	"sync"
)

func worker(jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
	defer wg.Done()
	for j := range jobs { // jobs 关闭后自动退出
		results <- j * 2
	}
}

func main() {
	jobs := make(chan int, 6)
	results := make(chan int, 6)
	var wg sync.WaitGroup

	for i := 0; i < 3; i++ { // 启动 3 个 worker
		wg.Add(1)
		go worker(jobs, results, &wg)
	}

	for j := 1; j <= 6; j++ { // 派发 6 个任务
		jobs <- j
	}
	close(jobs)

	wg.Wait()
	close(results)

	var out []int
	sum := 0
	for r := range results {
		out = append(out, r)
		sum += r
	}
	slices.Sort(out) // 到达顺序不定，排序后再输出
	fmt.Println("结果：", out, "总和：", sum)
}
```

运行结果：

```text
结果： [2 4 6 8 10 12] 总和： 42
```

## 常见错误

**1. 死锁：无缓冲通道在同一 goroutine 里先发后收**

```go
package main

import "fmt"

func main() {
	ch := make(chan int)
	ch <- 1 // 没有其他 goroutine 接收，永久阻塞
	fmt.Println(<-ch)
}
```

```text
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [chan send]:
```

`for range` 一个永远不关闭的通道同样会死锁。✅ 确保收发两端分属不同 goroutine，或使用容量足够的缓冲通道；发送完毕记得 `close(ch)`。

**2. 向已关闭通道发送，或重复关闭**

```go
package main

func main() {
	ch := make(chan int, 1)
	close(ch)
	ch <- 1 // 向已关闭的通道发送数据
}
```

```text
panic: send on closed channel
```

重复 `close(ch)` 也会崩溃：`panic: close of closed channel`。✅ 只由发送方在所有数据发完后 `close` 一次，之后不再发送。

**3. 向只读通道发送**

```go
package main

func bad(ch <-chan int) {
	ch <- 1 // 只读通道不能发送
}

func main() {
	ch := make(chan int)
	bad(ch)
}
```

```text
invalid operation: cannot send to receive-only channel <-chan int ch (variable of type <-chan int)
```

✅ 只写参数改成 `chan<- int`，或双向参数 `chan int`。

**4. 忘记 `make`，操作 `nil` 通道**

```go
package main

func main() {
	var ch chan int // nil 通道，忘了 make
	ch <- 1
}
```

```text
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [chan send (nil chan)]:
```

✅ 用 `ch := make(chan int)` 创建。（在 `select` 中，`nil` 通道的分支会被忽略，不会报错。）

## 小结

- `make(chan T)` 创建通道，`ch <- v` 发送，`v := <-ch` 接收；`var ch chan T` 是 `nil` 通道
- 无缓冲通道要求收发同时就绪；缓冲通道 `make(chan T, n)` 满发空收才阻塞，先进先出
- 发送方发完调用一次 `close(ch)`，接收方用 `for v := range ch` 或 `v, ok := <-ch` 判断结束
- 函数参数用 `<-chan T` / `chan<- T` 限制方向，误用直接编译报错
- `select` 多路监听，`default` 非阻塞，`time.After` 做单次超时

## 练习

1. 启动一个 goroutine 往 `chan int` 发送 `1~5` 的平方后关闭通道，主 goroutine 用 `for range` 累加并打印总和（`55`）。
2. 启动一个 goroutine 等待 150ms 后发送 `"ok"`，主 goroutine 用 `select` + `time.After(50ms)` 等待，超时打印 `"请求超时"`。

<details>
<summary>参考答案</summary>

练习 1：

```go
package main

import "fmt"

func main() {
	ch := make(chan int)
	go func() {
		for i := 1; i <= 5; i++ {
			ch <- i * i
		}
		close(ch)
	}()

	sum := 0
	for v := range ch {
		sum += v
	}
	fmt.Println(sum)
}
```

练习 2：

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	ch := make(chan string)
	go func() {
		time.Sleep(150 * time.Millisecond)
		ch <- "ok"
	}()

	select {
	case v := <-ch:
		fmt.Println(v)
	case <-time.After(50 * time.Millisecond):
		fmt.Println("请求超时")
	}
}
```

</details>
