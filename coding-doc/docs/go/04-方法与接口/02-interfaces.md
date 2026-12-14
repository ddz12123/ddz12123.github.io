# 4.2 接口

> 一句话：学会用接口描述行为、写出支持多态的代码，并避开接收者与 nil 接口的常见陷阱。

## 知识点 1：接口定义与隐式实现

**接口（interface）**只规定“需要具备哪些方法”，不关心具体是什么类型。签名里不写 `func`、不写接收者、不写方法体。

Go 没有 `implements` 关键字：**只要某个类型拥有接口要求的全部方法，就自动实现了这个接口**（也叫鸭子类型）。

```go
package main

import "fmt"

// 接口只声明“需要会哪些方法”
type Notifier interface {
	Send(msg string) string
}

type Email struct {
	Addr string
}

// 没有 implements，方法签名对上就自动实现 Notifier
func (e Email) Send(msg string) string {
	return fmt.Sprintf("发邮件到 %s：%s", e.Addr, msg)
}

func notify(n Notifier, msg string) {
	fmt.Println(n.Send(msg))
}

func main() {
	mail := Email{Addr: "a@example.com"}
	notify(mail, "欢迎注册")
}
```

运行结果：

```text
发邮件到 a@example.com：欢迎注册
```

## 知识点 2：多态：一套代码处理多种类型

接口变量内部同时记录着 `(具体类型, 具体值)`。调用方法时，会按实际装入的类型分发到对应实现——这就是**多态**。最常见的用法是把多种类型放进同一个接口切片里统一处理。

```go
package main

import "fmt"

type Notifier interface {
	Send(msg string) string
}

type Email struct{ Addr string }
type SMS struct{ Phone string }

func (e Email) Send(msg string) string {
	return fmt.Sprintf("邮件 -> %s：%s", e.Addr, msg)
}

func (s SMS) Send(msg string) string {
	return fmt.Sprintf("短信 -> %s：%s", s.Phone, msg)
}

func main() {
	// 不同类型放进同一个接口切片
	list := []Notifier{
		Email{Addr: "a@example.com"},
		SMS{Phone: "13800001111"},
	}
	for _, n := range list {
		fmt.Println(n.Send("系统维护通知"))
	}
}
```

运行结果：

```text
邮件 -> a@example.com：系统维护通知
短信 -> 13800001111：系统维护通知
```

## 知识点 3：值接收者与指针接收者对实现接口的影响

- **值接收者**的方法：`T` 和 `*T` 都算实现了接口。
- **指针接收者**的方法：只有 `*T` 实现了接口，值类型 `T` **没有**实现，直接传 `T` 会编译报错。

这也是 4.1 强调“同一类型接收者尽量保持一致”的关键原因。

```go
package main

import "fmt"

type Printer interface {
	Print()
}

type Doc struct {
	Title string
}

// 指针接收者：只有 *Doc 实现 Printer，Doc 没有
func (d *Doc) Print() {
	fmt.Println("打印文档：", d.Title)
}

func show(p Printer) {
	p.Print()
}

func main() {
	d := Doc{Title: "报告"}
	show(&d) // 必须传指针 &d；传 d 会编译报错
}
```

运行结果：

```text
打印文档： 报告
```

## 知识点 4：空接口 `any`

没有任何方法的接口，所有类型都自动实现它，因此能装下任意值。Go 1.18+ 引入了 `any`，它与 `interface{}` **完全等价**（类型别名），现代代码统一推荐写 `any`。

放进 `any` 后，编译器不知道里面原来的具体类型，不能直接做加减等运算，需要先取出来（见知识点 5）。

```go
package main

import "fmt"

func main() {
	// any 与 interface{} 完全等价（Go 1.18+ 推荐写 any）
	var x any

	x = 42
	fmt.Printf("%T %v\n", x, x)

	x = "hello"
	var y interface{} = x
	fmt.Printf("%T %v\n", y, y)

	x = []int{1, 2, 3}
	fmt.Printf("%T %v\n", x, x)
}
```

运行结果：

```text
int 42
string hello
[]int [1 2 3]
```

## 知识点 5：类型断言与 `type switch`

想从接口变量里取回具体类型的值，常用两种安全写法：

- **类型断言（comma ok）**：`v, ok := x.(T)`，猜错不会 panic，`ok` 为 `false`、`v` 为零值（和 3.2 查 map 的写法一致）。
- **`type switch`**：`switch v := x.(type)`，一次处理多种可能的类型；单个类型的 `case` 分支里，`v` 自动就是该具体类型。

```go
package main

import "fmt"

func describe(x any) {
	switch v := x.(type) {
	case int:
		fmt.Println("整数，加倍:", v*2)
	case string:
		fmt.Println("字符串，长度:", len(v))
	case bool:
		fmt.Println("布尔值:", v)
	default:
		fmt.Printf("其他类型: %T\n", v)
	}
}

func main() {
	var x any = "hello"

	// 安全类型断言：带 ok 不 panic
	if s, ok := x.(string); ok {
		fmt.Println("取出字符串:", s)
	}
	if n, ok := x.(int); !ok {
		fmt.Println("不是整数，n 是零值:", n)
	}

	describe(7)
	describe("Go")
	describe(true)
	describe(3.14)
}
```

运行结果：

```text
取出字符串: hello
不是整数，n 是零值: 0
整数，加倍: 14
字符串，长度: 2
布尔值: true
其他类型: float64
```

## 知识点 6：接口值为 `nil` 的经典陷阱

接口值内部是 `(类型, 值)` 两部分，**只有当这两部分都为空时，接口才等于 `nil`**。如果把一个值为 `nil` 的具体类型指针（叫 **typed nil**）放进接口，接口里记录了具体类型，此时 `接口 == nil` 会是 `false`。

```go
package main

import "fmt"

type MyErr struct{ Msg string }

func (e *MyErr) Error() string { return e.Msg }

// 错误写法：返回 typed nil，转成 error 后 != nil
func badCheck(fail bool) error {
	var err *MyErr = nil
	if fail {
		err = &MyErr{Msg: "出错了"}
	}
	return err
}

// 正确写法：没出错时直接返回 nil
func goodCheck(fail bool) error {
	if fail {
		return &MyErr{Msg: "出错了"}
	}
	return nil
}

func main() {
	var s fmt.Stringer
	fmt.Println("空接口 s == nil:", s == nil)

	e1 := badCheck(false)
	fmt.Printf("badCheck:  e1 == nil 为 %v，类型是 %T\n", e1 == nil, e1)

	e2 := goodCheck(false)
	fmt.Printf("goodCheck: e2 == nil 为 %v\n", e2 == nil)
}
```

运行结果：

```text
空接口 s == nil: true
badCheck:  e1 == nil 为 false，类型是 *main.MyErr
goodCheck: e2 == nil 为 true
```

:::warning
返回 `error` 或其他接口类型时，没有错误请直接写 `return nil`，不要返回一个类型为 `*MyErr`、值为 `nil` 的变量。
:::

## 知识点 7：常见标准库接口：`fmt.Stringer` 与 `error`

标准库里最常遇到的两个单方法接口：

- `fmt.Stringer`：只有 `String() string`。实现后，`fmt.Println` 等函数会自动调用它输出自定义文本。
- `error`：只有 `Error() string`。你在 2.5 起一直用的 `error` 本身就是一个接口（详见 4.3）。

```go
package main

import "fmt"

type Product struct {
	Name  string
	Price float64
}

// 实现 fmt.Stringer，fmt.Println 会自动调用
func (p Product) String() string {
	return fmt.Sprintf("%s（%.2f 元）", p.Name, p.Price)
}

type CodeError struct {
	Code int
	Msg  string
}

// 实现内置 error 接口（详见 4.3）
func (e CodeError) Error() string {
	return fmt.Sprintf("错误 %d：%s", e.Code, e.Msg)
}

func main() {
	p := Product{Name: "键盘", Price: 199}
	fmt.Println(p)

	var err error = CodeError{Code: 404, Msg: "资源不存在"}
	fmt.Println(err)
}
```

运行结果：

```text
键盘（199.00 元）
错误 404：资源不存在
```

## 知识点 8：小接口原则与 `io.Reader`

Go 推崇**小接口**（通常只有 1~3 个方法）：接口越小，能实现它的类型越多，越容易组合。实战中建议“先写具体类型，出现多种类型要统一处理时再抽小接口”，以及“参数尽量接受接口，返回值尽量返回具体类型”。

例如标准库的 `io.Reader` 只有一个方法 `Read(p []byte) (n int, err error)`，字符串读取器、文件、网络连接全都实现了它。

```go
package main

import (
	"fmt"
	"io"
	"strings"
)

// 参数收小接口 io.Reader，不关心数据来自字符串、文件还是网络
func readText(r io.Reader) (string, error) {
	data, err := io.ReadAll(r)
	return string(data), err
}

func main() {
	r := strings.NewReader("你好 Go")
	text, err := readText(r)
	if err != nil {
		fmt.Println("读取失败:", err)
		return
	}
	fmt.Println(text)
}
```

运行结果：

```text
你好 Go
```

## 常见错误

### 1. 指针接收者实现接口，却传了值类型

❌ 错误代码：

```go
d := Doc{Title: "报告"}
show(d) // Print 定义在 *Doc 上
```

真实报错：

```text
cannot use d (variable of struct type Doc) as Printer value in argument to show: Doc does not implement Printer (method Print has pointer receiver)
```

✅ 正确写法：传指针 `show(&d)`。

### 2. 对 `any` 变量直接运算

❌ 错误代码：

```go
var x any = 42
_ = x + 1
```

真实报错：

```text
invalid operation: x + 1 (mismatched types any and untyped int)
```

✅ 正确写法：先类型断言取出 `int` 再运算。

```go
if n, ok := x.(int); ok {
	fmt.Println(n + 1)
}
```

### 3. 不带 `ok` 的类型断言猜错导致 panic

❌ 错误代码：

```go
var x any = "hello"
_ = x.(int)
```

真实报错：

```text
panic: interface conversion: interface {} is string, not int
```

✅ 正确写法：始终用 `v, ok := x.(T)` 判断 `ok` 后再使用。

### 4. 在 `switch` 外面使用 `x.(type)`

❌ 错误代码：

```go
var x any = "hello"
_ = x.(type)
```

真实报错：

```text
invalid syntax tree: use of .(type) outside type switch
```

✅ 正确写法：只把 `x.(type)` 写在 `switch v := x.(type)` 语句里。

## 小结

- 接口定义方法签名集合；只要类型拥有全部方法就隐式实现，无需 `implements`。
- 接口值保存 `(具体类型, 具体值)`，可放进接口切片实现多态。
- 指针接收者方法只属于 `*T` 的方法集，传值 `T` 会报 `does not implement`。
- `any` 与 `interface{}` 等价；取回具体类型用 `v, ok := x.(T)` 或 `switch v := x.(type)`。
- 只有类型和值都为空时接口才等于 `nil`，返回 `error` 等接口时无错直接 `return nil`。
- 遵循小接口原则（1~3 个方法），如 `fmt.Stringer`、`error`、`io.Reader`。

## 练习

1. 定义接口 `Shape`（含 `Area() float64`），让 `Rect{W, H}` 和 `Circle{R}` 实现它，放进 `[]Shape` 计算总面积并保留两位小数输出。
2. 写函数 `toInt(x any) (int, bool)`，用类型断言提取 `int`，非 `int` 类型返回 `0, false`，分别传入 `42` 和 `"42"` 测试。
3. 定义 `User{Name string; Age int}` 并实现 `fmt.Stringer`，让 `fmt.Println(User{Name: "张三", Age: 20})` 输出 `User{Name: 张三, Age: 20}`。

<details>
<summary>练习 1 参考答案</summary>

```go
package main

import (
	"fmt"
	"math"
)

type Shape interface {
	Area() float64
}

type Rect struct{ W, H float64 }
type Circle struct{ R float64 }

func (r Rect) Area() float64   { return r.W * r.H }
func (c Circle) Area() float64 { return math.Pi * c.R * c.R }

func main() {
	shapes := []Shape{Rect{W: 3, H: 4}, Circle{R: 1}}
	total := 0.0
	for _, s := range shapes {
		total += s.Area()
	}
	fmt.Printf("总面积: %.2f\n", total)
}
```

</details>

<details>
<summary>练习 2 参考答案</summary>

```go
package main

import "fmt"

func toInt(x any) (int, bool) {
	n, ok := x.(int)
	return n, ok
}

func main() {
	fmt.Println(toInt(42))
	fmt.Println(toInt("42"))
}
```

</details>

<details>
<summary>练习 3 参考答案</summary>

```go
package main

import "fmt"

type User struct {
	Name string
	Age  int
}

func (u User) String() string {
	return fmt.Sprintf("User{Name: %s, Age: %d}", u.Name, u.Age)
}

func main() {
	fmt.Println(User{Name: "张三", Age: 20})
}
```

</details>
