# 5.4 context：传递取消信号与超时

> 一句话：学会用 `context` 沿调用链传递取消信号、超时和请求级数据，让 goroutine 能按需及时退出。

## 知识点 1：根 context：Background 与 TODO

创建带取消或超时功能的 context 前，需要一个起点（根 context），两者都是空且永不取消的：

- `context.Background()`：用于程序入口（`main`）、请求处理起点或测试
- `context.TODO()`：暂时还没想好该传哪个 context 时的占位符

```go
package main

import (
	"context"
	"fmt"
)

func main() {
	bg := context.Background()
	todo := context.TODO()

	_, bgHasDeadline := bg.Deadline()
	_, todoHasDeadline := todo.Deadline()
	fmt.Println("Background:", bg.Err(), bgHasDeadline)
	fmt.Println("TODO:", todo.Err(), todoHasDeadline)
}
```

运行结果：

```text
Background: <nil> false
TODO: <nil> false
```

## 知识点 2：WithCancel 手动取消

`context.WithCancel(parent)` 返回一个可取消的子 `ctx` 和对应的 `cancel` 函数。工作 goroutine 用 `select` 同时监听 `<-ctx.Done()` 和业务通道；调用 `cancel()` 后 `ctx.Done()` 会关闭，`ctx.Err()` 变为 `context.Canceled`。

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"sync"
)

func worker(ctx context.Context, jobs <-chan string, ack chan<- struct{}, wg *sync.WaitGroup) {
	defer wg.Done()
	for {
		select {
		case <-ctx.Done():
			fmt.Println("收到取消信号：", ctx.Err(), "是 Canceled:", errors.Is(ctx.Err(), context.Canceled))
			return
		case job := <-jobs:
			fmt.Println("处理任务：", job)
			ack <- struct{}{}
		}
	}
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	jobs := make(chan string)
	ack := make(chan struct{})
	var wg sync.WaitGroup

	wg.Add(1)
	go worker(ctx, jobs, ack, &wg)

	for _, job := range []string{"写代码", "跑测试"} {
		jobs <- job
		<-ack // 等任务处理完再发下一个，确保输出顺序固定
	}

	cancel() // 手动取消
	wg.Wait()
}
```

运行结果：

```text
处理任务： 写代码
处理任务： 跑测试
收到取消信号： context canceled 是 Canceled: true
```

## 知识点 3：WithTimeout 与 WithDeadline

- `context.WithTimeout(parent, d)`：经过时长 `d` 后自动取消
- `context.WithDeadline(parent, t)`：到达指定时刻 `t` 后自动取消

超时后，`ctx.Err()` 等于 `context.DeadlineExceeded`（可用 `errors.Is` 判断，详见 4.3）。

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

func slowTask(ctx context.Context) error {
	select {
	case <-time.After(200 * time.Millisecond): // 模拟耗时操作
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 50*time.Millisecond)
	defer cancel()

	err := slowTask(ctx)
	fmt.Println("err:", err)
	fmt.Println("是 DeadlineExceeded:", errors.Is(err, context.DeadlineExceeded))
}
```

运行结果：

```text
err: context deadline exceeded
是 DeadlineExceeded: true
```

`WithDeadline` 用法相同，只是传 `time.Time` 而非 `time.Duration`：

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	deadline := time.Now().Add(50 * time.Millisecond)
	ctx, cancel := context.WithDeadline(context.Background(), deadline)
	defer cancel()

	_, ok := ctx.Deadline()
	<-ctx.Done() // 等待到达截止时间
	fmt.Println("有截止时间:", ok, "原因:", ctx.Err())
}
```

运行结果：

```text
有截止时间: true 原因: context deadline exceeded
```

## 知识点 4：父子级联取消

父 `ctx` 取消或超时，由它派生出的所有子 `ctx` 都会跟着取消，并继承父级的 `Err()`：

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	parent, cancelParent := context.WithTimeout(context.Background(), 50*time.Millisecond)
	defer cancelParent()

	child, cancelChild := context.WithCancel(parent)
	defer cancelChild()

	<-child.Done() // 父级超时，子级也会一起取消
	fmt.Println("parent:", parent.Err())
	fmt.Println("child:", child.Err())
}
```

运行结果：

```text
parent: context deadline exceeded
child: context deadline exceeded
```

## 知识点 5：WithValue 传递请求级数据

`context.WithValue(parent, key, val)` 只用于传递请求范围的横切信息（如 trace ID、请求 ID），**不要用来传业务参数**（业务参数应老老实实写在函数参数里）。

key 必须用**自定义的未导出类型**，防止不同包都用 `"traceID"` 这类普通字符串造成冲突：

```go
package main

import (
	"context"
	"fmt"
)

type ctxKey string // 自定义未导出类型，避免和其他包的 key 冲突

const traceIDKey ctxKey = "traceID"

func printTrace(ctx context.Context) {
	if id, ok := ctx.Value(traceIDKey).(string); ok {
		fmt.Println("traceID:", id)
	}
	// 普通字符串 "traceID" 不会命中自定义类型 ctxKey("traceID")
	fmt.Println("用普通 string 取值:", ctx.Value("traceID"))
}

func main() {
	ctx := context.WithValue(context.Background(), traceIDKey, "req-1001")
	printTrace(ctx)
}
```

运行结果：

```text
traceID: req-1001
用普通 string 取值: <nil>
```

## 知识点 6：使用惯例

- `ctx` 作为函数**第一个参数**，统一命名为 `ctx`（例如 `func FindUser(ctx context.Context, id int64)`）
- **不要把 `ctx` 存进结构体字段**：它属于单次请求或任务，应沿调用链显式传递
- 创建 `WithCancel` / `WithTimeout` / `WithDeadline` 后**立刻写 `defer cancel()`**，释放计时器和内部引用
- 在 goroutine 循环里用 `select` 监听 `<-ctx.Done()`，并检查 `ctx.Err()` 区分 `context.Canceled` 与 `context.DeadlineExceeded`
- Web 服务里请求自带 context（标准库 `r.Context()`，Gin 为 `c.Request.Context()`），客户端断开时自动取消；详见 [Gin 配置读取与程序退出处理](../../gin/04-中间件与配置/03-配置读取与程序退出处理.md)

## 常见错误

**1. 传入 `nil` 当作 `ctx`**

```go
package main

import "context"

func wait(ctx context.Context) {
	<-ctx.Done()
}

func main() {
	wait(nil) // 错误：不要传 nil
}
```

```text
panic: runtime error: invalid memory address or nil pointer dereference
```

✅ 暂无现成 context 时传 `context.Background()` 或 `context.TODO()`。

**2. 忘记调用 `cancel()`**

```go
package main

import (
	"context"
	"fmt"
)

func main() {
	ctx, _ := context.WithCancel(context.Background()) // 丢弃了 cancel
	fmt.Println(ctx.Err())
}
```

`go vet` 会直接报警：

```text
the cancel function returned by context.WithCancel should be called, not discarded, to avoid a context leak
```

✅ 创建后紧跟 `defer cancel()`。

**3. 取消后继续复用同一个 `ctx`**

`ctx` 一旦取消或超时就无法恢复，`ctx.Done()` 会一直保持关闭状态，后续请求都会立刻失败。✅ 每次新任务或重试都要重新创建 `ctx`。

## 小结

- 顶层起点用 `context.Background()`，占位用 `context.TODO()`，绝不传 `nil`
- `WithCancel` 手动取消，`WithTimeout`/`WithDeadline` 超时取消，父取消会级联取消子
- `ctx` 作第一个参数、不存进结构体，创建后立刻 `defer cancel()`
- goroutine 里用 `select` 监听 `<-ctx.Done()`，用 `errors.Is` 检查 `context.Canceled` 或 `context.DeadlineExceeded`
- `WithValue` 只传请求级数据，且用自定义未导出类型作 key

## 练习

1. 写一个 `fetch(ctx context.Context) error` 函数模拟 150ms 耗时；在 `main` 中用 50ms 的 `WithTimeout` 调用它，超时时打印 `"失败： context deadline exceeded"`。
2. 定义自定义 key 类型 `type reqKey string`，用 `WithValue` 存入 `userID` 为 `42`，在 `handle(ctx context.Context)` 中取出并打印 `"当前用户： 42"`。

<details>
<summary>参考答案</summary>

练习 1：

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func fetch(ctx context.Context) error {
	select {
	case <-time.After(150 * time.Millisecond):
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 50*time.Millisecond)
	defer cancel()

	if err := fetch(ctx); err != nil {
		fmt.Println("失败：", err)
		return
	}
	fmt.Println("成功")
}
```

练习 2：

```go
package main

import (
	"context"
	"fmt"
)

type reqKey string

const userIDKey reqKey = "userID"

func handle(ctx context.Context) {
	if uid, ok := ctx.Value(userIDKey).(int); ok {
		fmt.Println("当前用户：", uid)
	}
}

func main() {
	ctx := context.WithValue(context.Background(), userIDKey, 42)
	handle(ctx)
}
```

</details>
