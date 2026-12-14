# 5.4 context：传递取消信号与超时

`context.Context` 沿调用链传递取消信号和截止时间，供下游及时中止阻塞工作。典型用途：goroutine 退出、带超时的网络/数据库调用、请求范围的数据传递。

## 任务无法被外部中断

没有 context 时，只有任务自身能决定何时停止，调用方无法取消一个长时间循环或等待中的任务：

```go
func worker() {
    for i := 0; ; i++ {
        fmt.Println("工作中，第", i+1, "次")
        time.Sleep(100 * time.Millisecond)
        if i >= 9 {
            return
        }
    }
}
```

（这段只有任务函数、没有 `main`，不能单独运行；完整可运行版本见「监听取消」一节。）

## Context 接口

| 方法 | 说明 |
| --- | --- |
| `Done()` | 返回 channel；上下文被取消时该 channel 关闭，监听它即监听取消 |
| `Err()` | 未取消时为 `nil`；取消后为 `context canceled`（手动取消）或 `context deadline exceeded`（超时） |
| `Deadline()` | 截止时间，无截止时第二个返回值 `ok=false` |
| `Value(key)` | 取请求范围数据，见「Value 与 HTTP 请求」 |

## 创建 context

创建句式统一返回两个值：`ctx` 向下传递，`cancel` 留在创建方调用。三种方式各写各的，不要在同一作用域连写三次 `ctx, cancel :=`（同名变量重复声明会编译报错）：

```go
// 手动取消
ctx, cancel := context.WithCancel(context.Background())
```

```go
// 超时自动取消
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
```

```go
// 按截止时刻取消，语义同 WithTimeout，只是传入 time.Time 而非时长
ctx, cancel := context.WithDeadline(context.Background(), time.Now().Add(2*time.Second))
```

父 context 取消或超时后，子 context 同步取消，`Err()` 继承父级原因：

```go
package main

import (
    "context"
    "fmt"
    "time"
)

func main() {
    parent, pcancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
    defer pcancel()
    child, ccancel := context.WithCancel(parent)
    defer ccancel()

    time.Sleep(250 * time.Millisecond)
    fmt.Println("parent:", parent.Err())   // context deadline exceeded
    fmt.Println("child:", child.Err())     // context deadline exceeded（随父级超时）

    ctx, cancel := context.WithCancel(context.Background())
    cancel()
    fmt.Println("manual:", ctx.Err())      // context canceled（手动取消）
}
```

输出：

```text
parent: context deadline exceeded
child: context deadline exceeded
manual: context canceled
```

## 监听取消

工作函数用 `select` 同时等待任务和 `ctx.Done()`，取消到达即退出：

```go
package main

import (
    "context"
    "fmt"
    "sync"
    "time"
)

func worker(ctx context.Context, jobs <-chan string, wg *sync.WaitGroup) {
    defer wg.Done()
    for {
        select {
        case <-ctx.Done():
            fmt.Println("收到取消信号，停止工作:", ctx.Err())
            return
        case job := <-jobs:
            fmt.Println("处理任务:", job)
        }
    }
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    jobs := make(chan string, 3)
    jobs <- "洗衣服"
    jobs <- "写代码"
    jobs <- "吃饭"

    var wg sync.WaitGroup
    wg.Add(1)
    go worker(ctx, jobs, &wg)

    time.Sleep(100 * time.Millisecond)   // 3 个任务先处理完
    cancel()
    wg.Wait()
}
```

输出：

```text
处理任务: 洗衣服
处理任务: 写代码
处理任务: 吃饭
收到取消信号，停止工作: context canceled
```

循环内反复创建 `time.After` 会不断产生计时器；需要取消/超时的循环场景用 context，单次等待可以用 5.2 的 `time.After` 写超时分支。

## defer cancel()

`WithCancel`/`WithTimeout` 创建后应立即 `defer cancel()`：它释放 context 占用的资源（超时场景为计时器）；手动取消场景下，漏调 `cancel()` 会让下游永远收不到信号。`go vet` 的 lostcancel 检查会报告未调用的 cancel。

## 传递规则

1. 函数签名第一个参数写 `ctx context.Context`，沿调用链传递：

```go
func FindUser(ctx context.Context, id int64) (*User, error) {
    // 调用数据库或外部接口时继续传入 ctx
}
```

2. 不把 ctx 存入结构体字段：ctx 属于一次任务/请求，存入长生命周期对象容易把已取消的 ctx 传给他人。
3. 不传 `nil`：无 ctx 时传 `context.Background()`，否则下游调用 `Done()` 会 panic。

支持 context 的库（数据库驱动、HTTP 客户端）收到取消后以 ctx 相关错误及时返回，不再阻塞等待。

## Value 与 HTTP 请求

`Value(key)` 用于传递请求级横切数据（如当前用户、请求 ID），不适合传业务参数——业务数据走函数参数或结构体字段，否则签名无法反映依赖。

HTTP 请求本身自带 context：客户端断开时 `r.Context()` 自动取消。标准库 handler 中的用法：

```go
package main

import (
    "fmt"
    "net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    fmt.Println("context 的 Err:", ctx.Err())   // 正常时为 nil
    fmt.Fprintln(w, "hello")
}

func main() {
    http.HandleFunc("/", handler)
    fmt.Println("服务启动：http://localhost:8080")
    http.ListenAndServe(":8080", nil)
}
```

Gin 中对应 `c.Request.Context()`，用法相同，见 [Gin 优雅停机](../../gin/04-中间件与配置/03-配置读取与程序退出处理.md)。

## 速查

| 写法 | 说明 |
| --- | --- |
| `context.Background()` | 顶层起点，本身不可取消 |
| `ctx, cancel := context.WithCancel(parent)` | 手动取消的子 context，须 `defer cancel()` |
| `ctx, cancel := context.WithTimeout(parent, d)` | `d` 后自动取消 |
| `<-ctx.Done()` | 等待取消信号 |
| `ctx.Err()` | `nil` / `context canceled` / `context deadline exceeded` |

## 注意事项

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 下游 goroutine 不退出 | 未监听 `ctx.Done()`，或 `cancel` 被丢弃 | 循环中加 `select` 监听；创建后立即 `defer cancel()` |
| 取消后用同一 ctx 发新请求持续失败 | ctx 取消后不可复用 | 新任务重新创建 ctx |
| 调用 `Done()` 时 panic | 传入 `nil` ctx | 传 `context.Background()` |
| 业务数据全塞 `Value`，签名看不出依赖 | 滥用 `Value` | 业务数据走参数/字段 |
