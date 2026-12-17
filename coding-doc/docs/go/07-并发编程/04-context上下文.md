# 7.4 context：取消信号与超时

发起一个请求或启动一批 goroutine 后，如果用户取消了或超时了，**`context`** 负责把“停下来”的信号沿着调用链传给所有子任务。

```mermaid
flowchart TD
    Root["context.Background()"] --> P["parent（WithTimeout 50ms）"]
    P --> C1["child 1（WithCancel）"]
    P --> C2["child 2（查询数据库）"]
```

**父级一旦取消或超时，所有子级会同时收到取消信号。**

## 1. 两个根起点：`Background` 与 `TODO`

- `context.Background()`：程序入口（`main`）、请求起点、测试里的标准根 context；
- `context.TODO()`：暂时还没想好该传哪个 context 时的占位符。

两者都永不取消；**绝不能传 `nil` 当 context**。

## 2. `WithCancel` 手动取消 & `WithTimeout` 超时取消

创建后**立刻写 `defer cancel()`** 释放内部计时器资源。任务里用 `select` 监听 `<-ctx.Done()`，通过 `ctx.Err()` 区分两种原因：

- 手动取消：`context.Canceled`；
- 超时 / 到达截止时间：`context.DeadlineExceeded`（`WithDeadline` 传具体时刻 `time.Time`，`WithTimeout` 传时长 `time.Duration`）。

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
	defer cancel() // 创建后立刻 defer 释放资源

	err := slowTask(ctx)
	fmt.Println("err:", err)
	fmt.Println("是否超时:", errors.Is(err, context.DeadlineExceeded))
}
```

预期输出：

```text
err: context deadline exceeded
是否超时: true
```

## 3. 父子级联取消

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

预期输出：

```text
parent: context deadline exceeded
child: context deadline exceeded
```

## 4. `WithValue` 传递请求级数据

只用来传 trace ID、request ID 这类横切信息，**业务参数老老实实写在函数参数里**。key 必须使用**自定义未导出类型**，防止不同包撞名：

```go
package main

import (
	"context"
	"fmt"
)

type ctxKey string

const traceIDKey ctxKey = "traceID"

func main() {
	ctx := context.WithValue(context.Background(), traceIDKey, "req-1001")
	if id, ok := ctx.Value(traceIDKey).(string); ok {
		fmt.Println("traceID:", id)
	}
	fmt.Println("普通 string 查不到:", ctx.Value("traceID"))
}
```

预期输出：

```text
traceID: req-1001
普通 string 查不到: <nil>
```

## 5. 五条使用惯例

1. `ctx` 放在函数**第一个参数**，统一命名 `ctx`（如 `FindUser(ctx context.Context, id int64)`）；
2. **不要把 `ctx` 存进结构体字段**，沿调用链显式传递；
3. 创建带取消/超时的 `ctx` 后**立刻 `defer cancel()`**；
4. 取消后的 `ctx` 不可复用，新任务/重试要新建；
5. Web 服务里请求自带 context（标准库 `r.Context()`，Gin 为 `c.Request.Context()`），详见 [Gin 配置读取与程序退出处理](../../gin/04-中间件与配置/03-配置读取与程序退出处理.md)。

## 常见错误速查

| 错误写法 | 问题 / 报错 | 改法 |
| --- | --- | --- |
| 传 `nil` 给 `ctx` | `panic: nil pointer dereference` | 传 `context.Background()` 或 `context.TODO()` |
| `ctx, _ := context.WithCancel(...)` | 泄漏资源（`go vet` 会报警） | 接住 `cancel` 并 `defer cancel()` |
| 把 `ctx` 存进结构体 | 生命周期混乱 | 始终作为第一个参数传递 |

## 本节小结

- 起点用 `Background()` / `TODO()`，绝不传 `nil`；
- `WithCancel` / `WithTimeout` / `WithDeadline` 创建后立刻 `defer cancel()`；
- 父级取消会级联取消子级；用 `errors.Is` 判断 `Canceled` / `DeadlineExceeded`；
- `WithValue` 仅传请求级元信息，key 用自定义未导出类型。
