# 5.1 goroutine：轻量级并发

goroutine 是由 Go 运行时管理的轻量级并发单元，在函数调用前加 `go` 关键字即可启动；`main` 函数本身运行在主 goroutine 中。

| 特点 | 说明 |
|------|------|
| 创建成本低 | 初始栈约 2KB（系统线程要 1~8MB） |
| 数量上限高 | 一台普通电脑可同时运行几十万个 goroutine |
| 切换开销小 | 由 Go 运行时在**用户态**调度，不陷入内核 |
| 语法极简 | 函数调用前加一个 `go` 关键字 |

## 启动 goroutine

| 写法 | 含义 |
|------|------|
| `go 函数名(实参)` | 启动一个 goroutine 执行该函数，主流程立即继续 |
| `go func() { … }()` | 启动一个 goroutine 执行匿名函数 |

`go` 语句**立刻返回**，不等 goroutine 执行完；多个 goroutine 的执行顺序由调度器决定，**不能依赖输出顺序**。

```go
package main

import (
    "fmt"
    "time"
)

func say(s string) {
    for i := 0; i < 3; i++ {
        fmt.Println(s, i)
        time.Sleep(100 * time.Millisecond)   // 睡 100 毫秒，模拟耗时
    }
}

func main() {
    go say("goroutine")     // 子 goroutine 并发执行
    say("main")             // 主 goroutine 执行
}
```

输出（顺序每次运行可能不同，但两个 goroutine 交替推进）：

```text
main 0
goroutine 0
goroutine 1
main 1
main 2
goroutine 2
```

## main 退出会终止所有 goroutine

`main` 返回时程序整体结束，其余 goroutine 无论是否执行完都被直接终止。把上例的 `say("main")` 删掉，只留一句：

```go
func main() {
    go say("goroutine")
}
```

运行结果**很可能什么都不输出**。所以启动 goroutine 后必须有等待手段：`time.Sleep` 硬等不可靠（睡短了任务没完成，睡长了浪费时间），标准做法是 `sync.WaitGroup`。

## 用 sync.WaitGroup 等待一组 goroutine

WaitGroup 是一个计数器：启动一个任务 `Add(1)`，任务结束 `Done()` 减 1，主流程 `Wait()` 等到计数归零。

- `wg.Add(1)` 在 `go` 语句**之前**调用：先登记要等的任务
- goroutine 内 `defer wg.Done()`：函数返回时减计数；panic 时 defer 也会执行，但 panic 本身仍会让整个程序崩溃（`os.Exit` 则连 defer 都不执行）
- 传指针 `&wg`：WaitGroup 传值等于拷贝计数器，`Done` 减的是副本
- 主流程 `wg.Wait()`：计数归零才放行

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func worker(id int, wg *sync.WaitGroup) {
    defer wg.Done()                    // 干完活计数减 1
    fmt.Printf("工人 %d 开始干活\n", id)
    time.Sleep(time.Second)            // 模拟干活
    fmt.Printf("工人 %d 干完了\n", id)
}

func main() {
    var wg sync.WaitGroup

    for i := 1; i <= 3; i++ {
        wg.Add(1)                      // 每启动一个任务，计数加 1
        go worker(i, &wg)              // 注意传指针
    }

    wg.Wait()                          // 阻塞，直到计数归零
    fmt.Println("所有工人都干完了")
}
```

输出（前六行顺序随机）：

```text
工人 3 开始干活
工人 1 开始干活
工人 2 开始干活
工人 1 干完了
工人 3 干完了
工人 2 干完了
所有工人都干完了
```

## 并发耗时验证

串行执行 5 个耗时 1 秒的下载任务要 5 秒，并发执行只要约 1 秒：

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func download(name string, wg *sync.WaitGroup) {
    defer wg.Done()
    time.Sleep(time.Second)            // 模拟下载耗时
    fmt.Println(name, "下载完成")
}

func main() {
    start := time.Now()
    var wg sync.WaitGroup

    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go download(fmt.Sprintf("文件%d", i), &wg)
    }
    wg.Wait()

    fmt.Println("总耗时：", time.Since(start))
}
```

输出：

```text
文件4 下载完成
文件1 下载完成
文件5 下载完成
文件2 下载完成
文件3 下载完成
总耗时： 1.001s
```

文件顺序随机；总耗时取决于**最慢的任务**，而不是所有任务耗时之和。

## 循环变量陷阱

在循环里启动 goroutine 时，闭包直接引用循环变量要小心：

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var wg sync.WaitGroup
    for i := 0; i < 3; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            fmt.Println(i)
        }()
    }
    wg.Wait()
}
```

| 写法 | 适用版本 | 说明 |
|------|------|------|
| 闭包直接引用 `i` | go.mod 的 go ≥1.22 | 每次迭代都是新变量，输出 0、1、2（顺序随机） |
| `go func(n int) { … }(i)` | 所有版本 | 把变量作为参数传入，老代码与面试题的通用写法 |

注意看的是 **go.mod 里的 go 版本**，不是安装的 Go 工具链版本：同一台机器装新版 Go，`go.mod` 写 `go 1.21` 的模块照样会输出 `3 3 3` 这类重复值。

```go
for i := 0; i < 3; i++ {
    go func(n int) {
        fmt.Println(n)      // 任何版本都输出 0、1、2（顺序随机）
    }(i)
}
```

## 常用操作速查

| 需求 | 写法 |
|------|------|
| 启动 goroutine | `go 函数名(实参)` |
| 等待一组 goroutine 结束 | `Add(1)` + `defer Done()` + `Wait()` |
| 统计耗时 | `start := time.Now()` … `time.Since(start)` |
| 循环里启动（兼容旧版本） | `go func(n int) { … }(i)` |

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| `fatal error: all goroutines are asleep - deadlock!` | 所有 goroutine 都在等待，程序卡死被强制终止。头号原因：WaitGroup 传值不传指针，`Done` 减的是副本的计数，`Wait` 永不归零 | 一律传 `&wg` |
| 程序直接结束，goroutine 一个字都没输出 | main 跑完退出，其余 goroutine 全部被终止 | 用 WaitGroup 的 `Wait()` 等齐再退出，不要用 `time.Sleep` 硬等 |
| `wg.Wait()` 提前放行，任务明明没跑完 | `Add` 写在了 goroutine 里面，`Wait` 先执行时计数还是 0，直接通过 | `wg.Add(1)` 必须在 `go` 语句**之前**调用 |
| 每次运行输出顺序都不一样 | 正常现象，执行顺序由调度器决定 | 不要依赖 goroutine 的执行顺序，需要顺序就用 5.2 的 channel 编排 |
| `go vet` 警告 `passes lock by value: sync.WaitGroup contains sync.noCopy` | WaitGroup 被整个拷贝了一份传进函数，副本上的计数加减无效 | 含锁/WaitGroup 的对象一律传指针；`go vet ./...` 能提前发现 |

## 本节小结

- goroutine 轻量（2KB 起步、用户态调度），`go 函数()` 即可启动；main 退出会终止所有 goroutine，必须有等待手段
- 等待用 WaitGroup：启动前 `Add(1)`、goroutine 内 `defer Done()`、主流程 `Wait()`；必须传指针 `&wg`
- 并发总耗时取决于最慢的任务，而非各任务耗时之和
- 循环里启动 goroutine：go.mod 的 go 版本 ≥1.22 时直接引用循环变量已安全；兼容旧代码时把变量当参数传入
