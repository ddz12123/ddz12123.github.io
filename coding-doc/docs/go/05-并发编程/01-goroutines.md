# 5.1 goroutine：轻量级并发

> 一句话：学会用 `go` 关键字同时跑多个任务，并用 `sync.WaitGroup` 等它们全部做完。

## 知识点 1：go 关键字与 main 退出

函数调用前加 `go`，就在一个新的 goroutine（Go 的轻量级线程）里运行它，当前代码**不等它**，继续往下走。

- `main` 函数本身就运行在主 goroutine 里
- `main` 一返回，整个程序立刻结束，其他 goroutine 无论做没做完都会被杀掉

```go
package main

import "fmt"

func main() {
	go fmt.Println("来自 goroutine")
	fmt.Println("main 结束")
}
```

运行结果（goroutine 那一行大概率不出现；多跑几次偶尔会出现）：

```text
main 结束
```

所以启动 goroutine 后，必须有办法等它做完。别用 `time.Sleep` 硬等（睡短了没做完，睡长了浪费），用下面的 WaitGroup。

## 知识点 2：用 WaitGroup 等待

`sync.WaitGroup` 是个计数器，三个方法：

- `wg.Add(1)`：登记一个任务，**必须在 `go` 之前**调用
- `wg.Done()`：任务做完，计数减 1，一般写 `defer wg.Done()`
- `wg.Wait()`：阻塞，直到计数归零

```go
package main

import (
	"fmt"
	"sync"
)

func square(i int, out []int, wg *sync.WaitGroup) {
	defer wg.Done() // 函数结束时计数减 1
	out[i] = i * i  // 每个 goroutine 只写自己的位置，互不干扰
}

func main() {
	var wg sync.WaitGroup
	squares := make([]int, 5)

	for i := 0; i < 5; i++ {
		wg.Add(1) // 启动前先登记：计数加 1
		go square(i, squares, &wg)
	}

	wg.Wait() // 阻塞，直到计数归零
	fmt.Println(squares)
}
```

运行结果（每次都一样）：

```text
[0 1 4 9 16]
```

`wg` 要传**指针** `&wg`，原因见「常见错误」。

:::tip
Go 1.25+ 可以用 `wg.Go(func() { ... })` 代替 `Add(1)` + `go` + `defer Done()` 三件套，效果相同。
:::

## 知识点 3：执行顺序不确定

多个 goroutine 谁先谁后由调度器决定，**不能依赖输出顺序**。

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	for i := 1; i <= 3; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			fmt.Println("工人", i, "干完了")
		}()
	}
	wg.Wait()
	fmt.Println("全部完成")
}
```

运行结果（前三行顺序每次可能不同，最后一行一定在最后）：

```text
工人 3 干完了
工人 1 干完了
工人 2 干完了
全部完成
```

需要确定的顺序，就像知识点 2 那样：让每个 goroutine 把结果写到自己的位置，等 `Wait()` 之后再统一输出；或用下一节的 channel。

## 知识点 4：循环变量（Go 1.22+）

上例的闭包直接用了循环变量 `i`。**Go 1.22 起，`for` 每一轮都有自己独立的 `i`**，所以这样写是安全的：

```go
package main

import (
	"fmt"
	"slices"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	ch := make(chan int, 3)

	for i := 0; i < 3; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			ch <- i // 闭包直接使用循环变量 i
		}()
	}

	wg.Wait()
	close(ch)

	var got []int
	for v := range ch {
		got = append(got, v)
	}
	slices.Sort(got) // 到达顺序不定，排序后再输出
	fmt.Println(got)
}
```

运行结果：

```text
[0 1 2]
```

:::warning
是否生效取决于 `go.mod` 里的 `go` 版本（`go 1.22` 及以上），不是你装的 Go 版本。老项目 `go.mod` 写着 `go 1.21` 或更低时，所有 goroutine 共用一个 `i`，见「常见错误」。
:::

## 知识点 5：goroutine 很轻，并发不等于并行

- **并发**：同一时间段内交替处理多个任务；**并行**：同一时刻真的有多个任务在多个 CPU 核上跑。Go 程序两者都支持。
- goroutine 初始只占约 2KB，开十万个也不吃力。
- `GOMAXPROCS`：同时执行 Go 代码的最大 CPU 核数，默认等于机器核数，一般不用改。

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	nums := make([]int, 100000)

	for i := 0; i < 100000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			nums[i] = i
		}()
	}
	wg.Wait()

	sum := 0
	for _, v := range nums {
		sum += v
	}
	fmt.Println("10 万个 goroutine 的结果之和：", sum)
	fmt.Println("CPU 核数：", runtime.NumCPU())
	fmt.Println("GOMAXPROCS：", runtime.GOMAXPROCS(0)) // 传 0 表示只查询
}
```

运行结果（后两行取决于你的机器）：

```text
10 万个 goroutine 的结果之和： 4999950000
CPU 核数： 16
GOMAXPROCS： 16
```

## 常见错误

**1. WaitGroup 传值而不是传指针**

```go
func worker(wg sync.WaitGroup) { // ❌ 拿到的是副本
	defer wg.Done()
	fmt.Println("干活")
}
```

`Done()` 减的是副本，原计数永远不归零，`Wait()` 一直等：

```text
干活
fatal error: all goroutines are asleep - deadlock!
```

`go vet` 能提前发现：`worker passes lock by value: sync.WaitGroup contains sync.noCopy`。

✅ 改成 `func worker(wg *sync.WaitGroup)`，调用时 `go worker(&wg)`。

**2. goroutine 里的 panic 会让整个程序崩溃**

```go
go func() {
	defer wg.Done()
	var m map[string]int
	m["a"] = 1 // 向 nil map 写入
}()
```

```text
panic: assignment to entry in nil map

goroutine 7 [running]:
```

`main` 里的 `recover` 接不住别的 goroutine 的 panic。✅ 需要兜底，就在该 goroutine 自己的函数里 `defer` + `recover()`（见 4.3）。

**3. go.mod 版本低于 1.22 时闭包共享循环变量**

`go.mod` 写 `go 1.21`，同样的循环会让所有 goroutine 看到循环结束后的 `i`（例子里加了 `time.Sleep` 只是为了让循环先跑完，稳定复现）：

```go
for i := 0; i < 3; i++ {
	wg.Add(1)
	go func() {
		defer wg.Done()
		time.Sleep(10 * time.Millisecond)
		fmt.Println(i)
	}()
}
```

```text
3
3
3
```

✅ 把 `go.mod` 升到 `go 1.22`+；或兼容老版本，把变量当参数传入：`go func(n int) { ... }(i)`。

## 小结

- `go f()` 启动 goroutine，立即返回；`main` 退出时其他 goroutine 全部被终止
- 等待用 `WaitGroup`：`go` 之前 `Add(1)`，goroutine 内 `defer Done()`，主流程 `Wait()`，且必须传指针
- goroutine 的执行顺序不确定；要确定结果，就把结果存起来等 `Wait()` 后再输出
- Go 1.22+（看 `go.mod`）循环变量每轮独立，闭包可直接用
- goroutine 极轻，开几万个没问题；`GOMAXPROCS` 默认等于核数

## 练习

1. 启动 3 个 goroutine，分别计算 1~10、11~20、21~30 的和，写入 `sums[0..2]`，等待结束后打印三个数及总和。
2. 把练习 1 里的 `wg.Add(1)` 移到 goroutine 内部（`go func() { wg.Add(1); ... }()`），多运行几次，观察会发生什么，并说明原因。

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
	var wg sync.WaitGroup
	sums := make([]int, 3)

	for g := 0; g < 3; g++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for n := g*10 + 1; n <= g*10+10; n++ {
				sums[g] += n
			}
		}()
	}
	wg.Wait()
	fmt.Println(sums, sums[0]+sums[1]+sums[2])
}
```

输出：`[55 155 255] 465`

练习 2：`Wait()` 可能先于 `Add(1)` 执行，此时计数还是 0，`Wait()` 直接放行，`main` 提前退出，结果不完整（`sums` 里出现 0）。所以 `Add` 必须在 `go` 之前调用。

</details>
