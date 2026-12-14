# 4.3 错误处理

> 一句话：理解 Go 的 `error` 返回值机制，学会创建、包装、判断错误，并知道什么时候用 `panic` 与 `recover`。

## 知识点 1：`error` 是内置接口，用 `if err != nil` 早返回

Go 没有 `try/catch`，错误是普通返回值（按约定放在最后一个返回值）。内置 `error` 的定义是一个单方法接口（接口见 4.2）：

```go
type error interface {
	Error() string
}
```

惯用节奏是**调用 → 判断 `if err != nil` → 出错就提前 `return`**，这样正常逻辑永远贴在最左边。不需要返回值时可写成紧凑形式 `if err := save(data); err != nil { return err }`。

```go
package main

import (
	"fmt"
	"strconv"
)

func parseAndDouble(s string) (int, error) {
	n, err := strconv.Atoi(s)
	if err != nil {
		// 出错立即返回，正常流程保持在最左侧
		return 0, err
	}
	return n * 2, nil
}

func main() {
	v, err := parseAndDouble("21")
	if err != nil {
		fmt.Println("解析失败:", err)
		return
	}
	fmt.Println("结果:", v)

	_, err = parseAndDouble("abc")
	if err != nil {
		fmt.Println("解析失败:", err)
		return
	}
}
```

运行结果：

```text
结果: 42
解析失败: strconv.Atoi: parsing "abc": invalid syntax
```

## 知识点 2：创建错误：`errors.New` 与 `fmt.Errorf`

- `errors.New`：创建固定文本错误。常定义为包级变量（叫**哨兵错误**，约定以 `Err` 开头，如标准库的 `os.ErrNotExist`、`io.EOF`），方便调用方识别。
- `fmt.Errorf`：创建带动态信息的错误，占位符用法与 `fmt.Printf` 相同。
- 习惯上错误信息用**小写开头、结尾不带标点**，方便后续拼接进更长的错误链。

```go
package main

import (
	"errors"
	"fmt"
)

// 哨兵错误：包级变量，约定以 Err 开头
var ErrInvalidAmount = errors.New("amount must be positive")

func withdraw(balance, amount float64) (float64, error) {
	if amount <= 0 {
		return balance, ErrInvalidAmount
	}
	if amount > balance {
		return balance, fmt.Errorf("insufficient balance: have %.2f, want %.2f", balance, amount)
	}
	return balance - amount, nil
}

func main() {
	if _, err := withdraw(100, -10); err != nil {
		fmt.Println("错误1:", err)
	}
	if _, err := withdraw(100, 150); err != nil {
		fmt.Println("错误2:", err)
	}
	rest, err := withdraw(100, 40)
	if err != nil {
		fmt.Println("错误3:", err)
		return
	}
	fmt.Printf("剩余: %.2f\n", rest)
}
```

运行结果：

```text
错误1: amount must be positive
错误2: insufficient balance: have 100.00, want 150.00
剩余: 60.00
```

## 知识点 3：包装错误 `%w` 与 `errors.Is`

向上返回错误时，用 `fmt.Errorf("上下文: %w", err)` 把原错误包进**错误链**；判断错误链中是否包含某个哨兵错误，一律用 `errors.Is`，不要用 `==`（`==` 只比最外层）。

:::tip
错误**要么处理，要么向上返回**，不要一边打印日志一边 `return err`，否则同一错误会在每层重复打印。也不要习惯性用 `_` 丢弃 `error`。
:::

```go
package main

import (
	"errors"
	"fmt"
)

var ErrNotFound = errors.New("record not found")

func findUser(id int) error {
	if id <= 0 {
		return ErrNotFound
	}
	return nil
}

func loadProfile(id int) error {
	if err := findUser(id); err != nil {
		// %w 把原错误包进错误链
		return fmt.Errorf("load profile %d: %w", id, err)
	}
	return nil
}

func main() {
	err := loadProfile(0)
	fmt.Println("错误信息:", err)
	fmt.Println("用 == 判断:", err == ErrNotFound)
	fmt.Println("用 errors.Is 判断:", errors.Is(err, ErrNotFound))
}
```

运行结果：

```text
错误信息: load profile 0: record not found
用 == 判断: false
用 errors.Is 判断: true
```

## 知识点 4：自定义错误类型与 `errors.As`

需要携带字段信息（如字段名、状态码）时，定义结构体并实现 `Error() string` 方法即可。调用方用 `errors.As(err, &target)` 从错误链中提取该类型，即使外层被 `%w` 包装过也能取出。

```go
package main

import (
	"errors"
	"fmt"
)

type ValidationError struct {
	Field string
	Msg   string
}

func (e *ValidationError) Error() string {
	return fmt.Sprintf("field %s: %s", e.Field, e.Msg)
}

func checkAge(age int) error {
	if age < 0 {
		return &ValidationError{Field: "age", Msg: "cannot be negative"}
	}
	return nil
}

func register(age int) error {
	if err := checkAge(age); err != nil {
		return fmt.Errorf("register failed: %w", err)
	}
	return nil
}

func main() {
	err := register(-3)
	var ve *ValidationError
	if errors.As(err, &ve) {
		fmt.Println("字段:", ve.Field)
		fmt.Println("原因:", ve.Msg)
		fmt.Println("完整:", err)
	}
}
```

运行结果：

```text
字段: age
原因: cannot be negative
完整: register failed: field age: cannot be negative
```

## 知识点 5：合并多个错误：`errors.Join`（Go 1.20+）

批量校验等场景需要一次返回多个错误时，用 `errors.Join` 合并；它会自动忽略 `nil`，并且合并后的错误仍支持 `errors.Is` 和 `errors.As`。

```go
package main

import (
	"errors"
	"fmt"
)

var (
	ErrEmptyName = errors.New("name is empty")
	ErrBadEmail  = errors.New("email is invalid")
)

func main() {
	// nil 会被自动忽略
	err := errors.Join(ErrEmptyName, nil, ErrBadEmail)
	fmt.Println(err)
	fmt.Println("含 ErrEmptyName:", errors.Is(err, ErrEmptyName))
	fmt.Println("含 ErrBadEmail:", errors.Is(err, ErrBadEmail))
}
```

运行结果：

```text
name is empty
email is invalid
含 ErrEmptyName: true
含 ErrBadEmail: true
```

## 知识点 6：`panic` 与 `recover`

- `panic` 会打印调用栈并退出程序，常见触发：切片下标越界、写入 `nil` map、解引用 `nil` 指针、变量整数除以 0、不带 `ok` 的类型断言失败。
- **何时用 `error` vs `panic`**：文件不存在、输入不合法、网络超时等可预期的失败一律用 `error`；只有程序有 bug 或启动缺关键配置等无法继续的情况才用 `panic`。
- `defer` 配合 `recover()` 可以接住正在发生的 panic 并返回其值，**必须由 `defer` 的函数直接调用**。`recover` 主要用于框架级兜底（如 Web 服务防止单个请求拖垮全局），不要把它当 `try/catch` 用。

```go
package main

import "fmt"

func riskyWork() {
	defer func() {
		// recover 必须由 defer 的函数直接调用
		if r := recover(); r != nil {
			fmt.Println("捕获到 panic:", r)
		}
	}()
	panic("unexpected failure")
}

func main() {
	riskyWork()
	fmt.Println("程序继续运行")
}
```

运行结果：

```text
捕获到 panic: unexpected failure
程序继续运行
```

## 常见错误

**1. 包装错误时误用 `%v`，导致 `errors.Is` 返回 `false`**

```go
// ❌ 错误：%v 只拼接文本，断掉了错误链
err := fmt.Errorf("query failed: %v", ErrNotFound)
fmt.Println(errors.Is(err, ErrNotFound)) // false
```

```go
// ✅ 正确：用 %w 保留错误链
err := fmt.Errorf("query failed: %w", ErrNotFound)
```

**2. 返回 typed nil 指针，让 `err != nil` 变成 `true`**

```go
// ❌ 错误：接口装了 (*MyError, nil)，并不等于真 nil（详见 4.2）
func bad() error {
	var e *MyError = nil
	return e
}
// err != nil: true
```

```go
// ✅ 正确：没有错误时直接返回 nil
func good() error {
	return nil
}
```

**3. 在 `defer` 调用的辅助函数里调用 `recover()`，拦不住 panic**

```go
// ❌ 错误：recover 必须由 defer 函数直接调用
func tryRecover() {
	if r := recover(); r != nil {
		fmt.Println("捕获:", r)
	}
}
func main() {
	defer func() {
		tryRecover()
	}()
	panic("boom")
}
```

运行报错：

```text
panic: boom
goroutine 1 [running]:
main.main()
```

```go
// ✅ 正确：把 recover() 直接写在 defer 的匿名函数里
defer func() {
	if r := recover(); r != nil {
		fmt.Println("捕获:", r)
	}
}()
```

**4. 对 `nil` 错误调用 `err.Error()` 直接 panic**

```go
// ❌ 错误
var err error
fmt.Println(err.Error())
```

运行报错：

```text
panic: runtime error: invalid memory address or nil pointer dereference
```

```go
// ✅ 正确：先判 err != nil 再调用 err.Error()
if err != nil {
	fmt.Println(err.Error())
}
```

## 小结

- `error` 是内置单方法接口 `Error() string`，Go 用返回 `(结果, error)` 代替异常机制。
- 固定节奏：调用后立刻 `if err != nil`，出错早返回，正常逻辑靠左写；别用 `_` 吞错误。
- 创建错误用 `errors.New`（哨兵错误以 `Err` 开头）或 `fmt.Errorf`（小写开头、无结尾标点）。
- 包装用 `%w`、判断哨兵错误用 `errors.Is`、提取自定义错误用 `errors.As`、合并多错误用 `errors.Join`（Go 1.20+）。
- 可预期失败一律用 `error`；`panic` 留给不可恢复的 bug，`defer` + `recover()` 只做框架级兜底。

## 练习

1. 定义哨兵错误 `ErrZeroDivisor`，写 `divide(a, b int) (int, error)` 与包装它的 `calc`，在 `main` 中用 `errors.Is` 判断。

<details>
<summary>参考答案</summary>

```go
package main

import (
	"errors"
	"fmt"
)

var ErrZeroDivisor = errors.New("divisor cannot be zero")

func divide(a, b int) (int, error) {
	if b == 0 {
		return 0, ErrZeroDivisor
	}
	return a / b, nil
}

func calc(a, b int) (int, error) {
	v, err := divide(a, b)
	if err != nil {
		return 0, fmt.Errorf("calc failed: %w", err)
	}
	return v, nil
}

func main() {
	_, err := calc(10, 0)
	fmt.Println("是否为除零错误:", errors.Is(err, ErrZeroDivisor))
}
```

输出：`是否为除零错误: true`

</details>

2. 自定义结构体 `HTTPError`（含 `Code` 和 `Msg` 字段）实现 `error`，包装后用 `errors.As` 提取并打印 `Code`。

<details>
<summary>参考答案</summary>

```go
package main

import (
	"errors"
	"fmt"
)

type HTTPError struct {
	Code int
	Msg  string
}

func (e *HTTPError) Error() string {
	return fmt.Sprintf("http %d: %s", e.Code, e.Msg)
}

func fetch() error {
	return fmt.Errorf("request failed: %w", &HTTPError{Code: 404, Msg: "not found"})
}

func main() {
	err := fetch()
	var he *HTTPError
	if errors.As(err, &he) {
		fmt.Println("状态码:", he.Code)
	}
}
```

输出：`状态码: 404`

</details>

3. 写一个兜底函数 `safeRun(fn func()) (err error)`，用 `defer` + `recover()` 把 `fn` 中发生的 `panic` 转成 `error` 返回。

<details>
<summary>参考答案</summary>

```go
package main

import "fmt"

func safeRun(fn func()) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("recovered panic: %v", r)
		}
	}()
	fn()
	return nil
}

func main() {
	err := safeRun(func() {
		panic("boom")
	})
	fmt.Println("err:", err)
}
```

输出：`err: recovered panic: boom`

</details>
