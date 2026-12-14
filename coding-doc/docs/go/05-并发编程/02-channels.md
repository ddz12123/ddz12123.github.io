# 5.2 channel 通道

channel 是 goroutine 之间传递数据的管道：一端发送、一端接收。Go 的原则是**不要通过共享内存来通信，而要通过通信来共享内存**。

## 创建与收发

创建用 `make`，元素类型在创建时确定：`ch := make(chan int)` 是传递 `int` 的通道。只声明不创建（`var ch chan int`）得到 nil 通道，单独收发会永久阻塞（放进 `select` 时该分支永不就绪，可用来禁用分支）。channel 是强类型的：`chan string` 只能收发 `string`。

| 操作 | 语法 | 说明 |
|------|------|------|
| 创建 | `ch := make(chan int)` | 创建传递 int 的通道，**必须用 make** |
| 发送 | `ch <- v` | 把 v 放进通道 |
| 接收 | `v := <-ch` | 从通道取出值 |

箭头的方向就是数据流向：`ch <- v` 把 v 送进 ch，`v := <-ch` 从 ch 取出来。

```go
package main

import (
    "fmt"
    "time"
)

func cook(ch chan string) {
    time.Sleep(time.Second)      // 模拟做菜
    ch <- "鱼香肉丝"              // 做好了，放进通道
}

func main() {
    ch := make(chan string)

    go cook(ch)

    dish := <-ch                 // 阻塞，直到有数据
    fmt.Println("上菜：", dish)
}
```

输出：

```text
上菜： 鱼香肉丝
```

这里**不需要 WaitGroup**：`<-ch` 会一直等到数据到来，天然完成了等待。

## 无缓冲通道

无缓冲 channel（`make(chan int)`）要求发送方和接收方**同时就绪**：

| 操作 | 行为 |
|------|------|
| 发送 `ch <- v` | 阻塞，直到有人来取 |
| 接收 `v := <-ch` | 阻塞，直到有人来送 |

等不到配对的另一方时，程序直接崩溃：

```go
func main() {
    ch := make(chan int)
    ch <- 1        // 主 goroutine 在这等人接收，但没有别的 goroutine 了
    fmt.Println(<-ch)
}
// fatal error: all goroutines are asleep - deadlock!
```

> 看到 `deadlock`，先检查收发两端是否有一端被忘了放进 goroutine——收发两端至少要有一端在**另一个 goroutine** 里运行。

## 缓冲通道

`make(chan int, 3)` 的容量是 3，缓冲区能先存 3 个值；不写容量就是无缓冲。

| 场景 | 发送方 `ch <- v` | 接收方 `v := <-ch` |
|------|------|------|
| 缓冲区没满 | 直接放进缓冲区，不阻塞 | 缓冲区非空就有数据，不阻塞 |
| 缓冲区满了 | **阻塞**，等人取走一个 | 有数据可取，不阻塞 |
| 缓冲区空了 | 还能放，不阻塞 | **阻塞**，等新数据进来 |

满或空时，行为与无缓冲一致：卡住等对方。

```go
ch := make(chan int, 3)    // 容量为 3

ch <- 1      // 不阻塞（缓冲区 1/3）
ch <- 2      // 不阻塞（2/3）
ch <- 3      // 不阻塞（3/3 满了）
// ch <- 4   // 阻塞——缓冲区满，必须等人取走才能放

fmt.Println(<-ch)    // 1（先进先出）
fmt.Println(<-ch)    // 2
```

## close 与 for range

| 写法 | 含义 |
|------|------|
| `close(ch)` | 关闭通道，表示"没有更多数据了" |
| `for v := range ch` | 持续接收，通道关闭后循环自动结束 |
| `v, ok := <-ch` | ok 为 false 表示通道已关闭且取空 |

```go
package main

import "fmt"

func produce(ch chan int) {
    for i := 1; i <= 5; i++ {
        ch <- i
    }
    close(ch)                  // 发完了，关闭
}

func main() {
    ch := make(chan int)
    go produce(ch)

    for v := range ch {        // 通道关闭后自动结束循环
        fmt.Println("收到：", v)
    }
    fmt.Println("接收完毕")
}
```

输出：

```text
收到： 1
收到： 2
收到： 3
收到： 4
收到： 5
接收完毕
```

从已关闭的 channel 接收：**先把缓冲里剩下的值按序取完，取空后才立即返回零值**（缓冲通道里只发了 1、2 就 close，接收依次得到 1、2、0）：

```go
ch := make(chan int)
close(ch)
v, ok := <-ch    // v=0（int 的零值），ok=false：已关闭且取空
```

> close 只能由**发送方**调用一次：向已关闭的 channel 发送 → panic；重复 close → panic。从已关闭的 channel 接收则安全。**不 close 也不会泄漏**（channel 会被垃圾回收），只有接收方需要知道"数据发完了"时才必须 close。

## select

select 同时监听多个通道，哪个先就绪就执行哪个分支；每次只执行**一个**分支，要持续监听就用 for 循环包住。

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() { time.Sleep(1 * time.Second); ch1 <- "来自通道1" }()
    go func() { time.Sleep(2 * time.Second); ch2 <- "来自通道2" }()

    for i := 0; i < 2; i++ {
        select {
        case msg1 := <-ch1:
            fmt.Println(msg1)
        case msg2 := <-ch2:
            fmt.Println(msg2)
        }
    }
}
```

输出（按就绪先后）：

```text
来自通道1
来自通道2
```

经典用法是用 select 做超时控制：

```go
select {
case result := <-ch:
    fmt.Println("拿到结果：", result)
case <-time.After(3 * time.Second):     // 3 秒后这个 channel 会有数据
    fmt.Println("超时了，不等了！")
}
```

`time.After(d)` 返回一个 d 时间后才来数据的通道，谁先就绪就走谁。

## 单向通道

| 写法 | 含义 |
|------|------|
| `<-chan int` | 只读通道：只能接收 |
| `chan<- int` | 只写通道：只能发送 |

在只读通道上发送，直接编译报错：

```text
invalid operation: cannot send to receive-only channel <-chan int jobs (variable of type <-chan int)
```

方向限制把"误用通道方向"从运行时事故提前成**编译错误**。典型用法见下面的工作池：worker 只读 jobs、只写 results。

## 工作池（Worker Pool）

固定数量的 worker 并发消费任务：`jobs` 派发任务 → N 个 worker（WaitGroup 管理）→ `results` 收集结果。派发完 `close(jobs)`，worker 的 `for range` 随之结束。

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func worker(id int, jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
    defer wg.Done()
    for j := range jobs {                    // 不断从任务通道取活干
        time.Sleep(100 * time.Millisecond)   // 模拟干活
        fmt.Printf("工人%d 完成任务%d\n", id, j)
        results <- j * 2
    }
}

func main() {
    jobs := make(chan int, 10)
    results := make(chan int, 10)
    var wg sync.WaitGroup

    for w := 1; w <= 3; w++ {
        wg.Add(1)
        go worker(w, jobs, results, &wg)
    }

    for j := 1; j <= 9; j++ {
        jobs <- j
    }
    close(jobs)          // 任务派完，worker range 到关闭就结束

    wg.Wait()
    close(results)

    sum := 0
    for r := range results {
        sum += r
    }
    fmt.Println("结果总和：", sum)
}
```

输出（中间各行顺序随机）：

```text
工人2 完成任务1
工人1 完成任务2
……
结果总和： 90
```

- worker 内 `for j := range jobs`：`close(jobs)` 后循环自动结束
- worker 参数声明为单向通道 `<-`chan` / `chan<-`，函数体里误用方向会编译报错

## 常用操作速查

| 需求 | 写法 |
|------|------|
| 创建 | `ch := make(chan T)` / `ch := make(chan T, n)` |
| 发送 / 接收 | `ch <- v` / `v := <-ch` |
| 判断是否取空 | `v, ok := <-ch` |
| 持续接收直到关闭 | `for v := range ch` |
| 关闭（发送方） | `close(ch)` |
| 多路监听 | `select { case v := <-ch1: … }` |
| 超时控制 | `select` + `time.After(d)` |
| 参数方向限制 | `<-chan T`（只读）/ `chan<- T`（只写） |

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| `fatal error: all goroutines are asleep - deadlock!` | 收/发永远等不到配对的另一方，全体卡死 | 最常见：忘了用 `go` 启动发送方/接收方；或 for range 一个不 close 的 channel——发送完记得 `close(ch)` |
| `panic: send on closed channel` | 往已经关闭的 channel 里塞数据 | close 只能由**发送方**调用一次；发完数据再 close，之后绝不发送 |
| `panic: close of closed channel` | 同一个 channel close 了两次 | 只在发送方 close 一次；多处收尾时改用单独的 done channel 协调 |
| `var ch chan int` 忘了 make，程序卡死无任何输出 | nil channel：单独收发都会**永久阻塞**（放进 select 时该分支永不就绪） | 声明+创建一步到位：`ch := make(chan int)` |

## 本节小结

- channel 是 goroutine 间传数据的管道：`ch <- v` 发、`v := <-ch` 收；无缓冲要求收发双方同时就绪，有缓冲在未满/非空时不阻塞
- close 由**发送方**发完数据后调用一次：接收方 `for v := range ch` 自动收尾，`v, ok := <-ch` 用 ok 判断是否取空
- select 同时监听多个通道、哪个先就绪走哪个，配 `time.After` 实现超时；`<-chan` / `chan<-` 限定方向，方向用错编译期即被拦截
- 工作池（固定 worker + jobs/results 两通道 + WaitGroup）是并发任务分发的通用骨架
