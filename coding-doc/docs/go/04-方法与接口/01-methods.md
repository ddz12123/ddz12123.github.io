# 4.1 方法

> 一句话：学会给类型绑定方法、选对值接收者与指针接收者，并用构造函数和嵌入组织代码。

## 知识点 1：方法定义与接收者语法

**方法（method）**就是挂在某个类型上的函数，语法只是在 `func` 和方法名之间多了一对括号，用来声明**接收者（receiver）**（即这个方法属于谁）。

- 方法写在结构体大括号外面，靠接收者与类型关联。
- 接收者名习惯用类型首字母小写（类似其他语言的 `self`/`this`，但必须显式写出来）。
- 不同类型可以有同名方法，互不冲突；方法名首字母大写才对外包可见（见 2.1）。

```go
package main

import "fmt"

type Student struct {
	Name  string
	Score float64
}

type Teacher struct {
	Name string
}

// 给 Student 定义 Hello 方法，s 是接收者变量
func (s Student) Hello() {
	fmt.Println("我是学生", s.Name)
}

// 不同类型可以有同名方法，互不冲突
func (t Teacher) Hello() {
	fmt.Println("我是老师", t.Name)
}

func main() {
	stu := Student{Name: "张三", Score: 85}
	tea := Teacher{Name: "李老师"}
	stu.Hello()
	tea.Hello()
}
```

运行结果：

```text
我是学生 张三
我是老师 李老师
```

## 知识点 2：值接收者与指针接收者

接收者是否带 `*`，决定了方法拿到的是原值的副本还是地址（和 3.3、3.4 讲的传值与传指针同理）：

- **值接收者** `(s Student)`：拿到调用者的副本，改字段不会影响原结构体。
- **指针接收者** `(s *Student)`：拿到调用者的地址，改字段会直接修改原结构体。

```go
package main

import "fmt"

type Student struct {
	Name  string
	Score float64
}

// 值接收者：s 是副本，修改不影响原值
func (s Student) SetScoreValue(score float64) {
	s.Score = score
}

// 指针接收者：s 指向原值，修改会生效
func (s *Student) SetScorePtr(score float64) {
	s.Score = score
}

func main() {
	stu := Student{Name: "张三", Score: 80}

	stu.SetScoreValue(100)
	fmt.Println("值接收者调用后:", stu.Score)

	stu.SetScorePtr(100)
	fmt.Println("指针接收者调用后:", stu.Score)
}
```

运行结果：

```text
值接收者调用后: 80
指针接收者调用后: 100
```

## 知识点 3：调用时的自动取地址与自动解引用

只要调用者是可取地址的变量，调用时一律用点号 `.` 即可——Go 会自动补 `&` 或 `*`。

```go
package main

import "fmt"

type Student struct {
	Name  string
	Score float64
}

func (s Student) Info() string {
	return fmt.Sprintf("%s: %.0f", s.Name, s.Score)
}

func (s *Student) SetScore(score float64) {
	s.Score = score
}

func main() {
	stu := Student{Name: "张三", Score: 80}
	stu.SetScore(95) // 自动取地址，等价于 (&stu).SetScore(95)
	fmt.Println(stu.Info())

	p := &Student{Name: "李四", Score: 70}
	p.SetScore(88)
	fmt.Println(p.Info()) // 自动解引用，等价于 (*p).Info()
}
```

运行结果：

```text
张三: 95
李四: 88
```

:::tip
自动取地址只对变量有效；结构体字面量、map 元素、函数返回值都取不到地址，直接调指针接收者方法会编译报错（见下方“常见错误”）。
:::

## 知识点 4：何时选值接收者还是指针接收者

记住 4 条原则：

1. **需要修改接收者**：必须用指针接收者。
2. **结构体较大**（避免每次调用复制整份数据）：用指针接收者。
3. **小且只读的类型**（如坐标点、温度）：用值接收者。
4. **同一类型保持一致**：只要有一个方法用了指针接收者，其他方法通常也用指针接收者（这会影响接口实现，见 4.2）。

```go
package main

import (
	"fmt"
	"math"
)

// 小且只读：统一用值接收者
type Point struct {
	X, Y float64
}

func (p Point) Distance() float64 {
	return math.Hypot(p.X, p.Y)
}

// 需要修改内部状态：统一用指针接收者
type Counter struct {
	n int
}

func (c *Counter) Inc() {
	c.n++
}

func (c *Counter) Value() int {
	return c.n
}

func main() {
	p := Point{X: 3, Y: 4}
	fmt.Println("距离:", p.Distance())

	var c Counter
	c.Inc()
	c.Inc()
	fmt.Println("计数:", c.Value())
}
```

运行结果：

```text
距离: 5
计数: 2
```

## 知识点 5：给非结构体自定义类型定义方法

任何在**当前包内**用 `type` 定义的具名类型都能挂方法，不限于结构体。不能直接给内置类型（如 `int`）或其他包的类型加方法，需要先套一层自己的类型。

```go
package main

import "fmt"

// 基于 float64 定义新类型 Celsius
type Celsius float64

func (c Celsius) ToFahrenheit() float64 {
	return float64(c)*9/5 + 32
}

func (c Celsius) IsBoiling() bool {
	return c >= 100
}

func main() {
	t := Celsius(36.6)
	fmt.Printf("%.1f°C = %.2f°F，沸腾了吗：%v\n", t, t.ToFahrenheit(), t.IsBoiling())
	fmt.Printf("100°C 沸腾了吗：%v\n", Celsius(100).IsBoiling())
}
```

运行结果：

```text
36.6°C = 97.88°F，沸腾了吗：false
100°C 沸腾了吗：true
```

## 知识点 6：构造函数 `NewXxx` 约定

Go 没有构造函数语法。社区统一约定写一个 `New类型名` 的普通函数，用来做字段初始化和参数校验，通常返回结构体指针（Go 允许安全返回局部变量的地址，见 3.4）。

```go
package main

import "fmt"

type Account struct {
	Owner   string
	Balance float64
}

// 构造函数约定：New + 类型名，通常返回指针
func NewAccount(owner string, initial float64) *Account {
	if initial < 0 {
		initial = 0
	}
	return &Account{
		Owner:   owner,
		Balance: initial,
	}
}

func (a *Account) Deposit(amount float64) {
	a.Balance += amount
}

func main() {
	acc := NewAccount("张三", 100)
	acc.Deposit(50)
	fmt.Printf("%s 的余额：%.2f\n", acc.Owner, acc.Balance)
}
```

运行结果：

```text
张三 的余额：150.00
```

## 知识点 7：通过结构体嵌入复用方法

Go 没有继承，而是通过**组合（composition）**：把一个结构体匿名嵌入到另一个结构体里，外层类型会自动获得它的字段（见 3.3）和方法。如果外层定义了同名方法，会覆盖内层方法；想调回原方法时，加上被嵌入的类型名即可。

```go
package main

import "fmt"

type Animal struct {
	Name string
}

func (a Animal) Eat() {
	fmt.Println(a.Name, "在吃东西")
}

func (a Animal) Speak() string {
	return a.Name + "：发出声音"
}

type Dog struct {
	Animal // 匿名嵌入，自动获得 Animal 的字段和方法
}

// 定义同名方法，覆盖 Animal.Speak
func (d Dog) Speak() string {
	return d.Name + "：汪汪！"
}

func main() {
	d := Dog{Animal: Animal{Name: "旺财"}}
	d.Eat()                       // 调用提升来的方法
	fmt.Println(d.Speak())        // 优先调用外层方法
	fmt.Println(d.Animal.Speak()) // 显式调用被覆盖的原方法
}
```

运行结果：

```text
旺财 在吃东西
旺财：汪汪！
旺财：发出声音
```

## 知识点 8：方法值与方法表达式

方法本身也可以当成函数值传递（比如作为回调）：

- **方法值** `c.Add`：已经绑定了具体变量 `c`，调用时只传方法参数。
- **方法表达式** `(*Counter).Add`：不绑定具体变量，调用时把接收者作为第一个参数传进去。

```go
package main

import "fmt"

type Counter struct {
	n int
}

func (c *Counter) Add(delta int) {
	c.n += delta
}

func main() {
	var c Counter

	// 方法值：绑定了具体变量 c
	addToC := c.Add
	addToC(5)
	fmt.Println("方法值调用后:", c.n)

	// 方法表达式：把接收者作为第一个参数传入
	addFn := (*Counter).Add
	addFn(&c, 10)
	fmt.Println("方法表达式调用后:", c.n)
}
```

运行结果：

```text
方法值调用后: 5
方法表达式调用后: 15
```

## 常见错误

### 1. 对不可取地址的值调用指针接收者方法

❌ 错误代码：

```go
Student{Name: "张三"}.SetScore(100)
// 或对 map 元素：
m := map[string]Student{"a": {Name: "张三"}}
m["a"].SetScore(100)
```

真实报错：

```text
cannot call pointer method SetScore on Student
```

✅ 正确写法：先存入变量，再调用（map 元素需取出、改完再写回）。

```go
stu := Student{Name: "张三"}
stu.SetScore(100)
```

### 2. 给内置类型或其他包的类型加方法

❌ 错误代码：

```go
func (n int) Double() int {
	return n * 2
}
```

真实报错：

```text
cannot define new methods on non-local type int
```

✅ 正确写法：在本包内用 `type` 定义新类型再挂方法。

```go
type MyInt int

func (n MyInt) Double() int {
	return int(n) * 2
}
```

### 3. 值接收者修改字段（不报错但不生效）

❌ 错误现象：接收者写成 `(s Student)`，在方法里改 `s.Score = 100`，编译运行都不报错，但原值 `stu.Score` 没变（见知识点 2）。

✅ 正确写法：凡是要修改原结构体，接收者加上 `*`，写成 `(s *Student)`。

## 小结

- 方法 = 函数 + 接收者，独立写在类型外面；不同类型可以有同名方法。
- 值接收者拿到副本改不动原值，指针接收者拿到地址可改原值；对变量调用时 Go 自动取地址/解引用。
- 改状态、大结构体用指针接收者，小且只读用值接收者，同一类型尽量保持一致。
- 本包内用 `type` 定义的任意具名类型都能挂方法；构造函数惯例写 `New类型名(...) *类型名`。
- 匿名嵌入可以复用并覆盖方法，用 `外层.内层类型.方法()` 还能调回被覆盖的方法。

## 练习

1. 定义 `Rectangle`（含 `Width`、`Height`），添加值接收者方法 `Area() float64` 和指针接收者方法 `Scale(factor float64)` 并测试缩放前后面积。
2. 基于 `int` 定义 `type Score int`，添加方法 `IsPass() bool`（`>= 60` 返回 `true`），分别测试 `59` 和 `75`。
3. 定义 `Person`（含 `Name` 字段和 `Greet()` 方法），匿名嵌入到 `Employee`（多一个 `Title` 字段），让 `Employee` 覆盖 `Greet()` 并先调用 `Person.Greet()` 再打印职位。

<details>
<summary>练习 1 参考答案</summary>

```go
package main

import "fmt"

type Rectangle struct {
	Width, Height float64
}

func (r Rectangle) Area() float64 {
	return r.Width * r.Height
}

func (r *Rectangle) Scale(factor float64) {
	r.Width *= factor
	r.Height *= factor
}

func main() {
	r := Rectangle{Width: 3, Height: 4}
	fmt.Println("缩放前面积:", r.Area())
	r.Scale(2)
	fmt.Println("缩放后面积:", r.Area())
}
```

</details>

<details>
<summary>练习 2 参考答案</summary>

```go
package main

import "fmt"

type Score int

func (s Score) IsPass() bool {
	return s >= 60
}

func main() {
	fmt.Println(Score(59).IsPass())
	fmt.Println(Score(75).IsPass())
}
```

</details>

<details>
<summary>练习 3 参考答案</summary>

```go
package main

import "fmt"

type Person struct {
	Name string
}

func (p Person) Greet() {
	fmt.Println("你好，我是", p.Name)
}

type Employee struct {
	Person
	Title string
}

func (e Employee) Greet() {
	e.Person.Greet()
	fmt.Println("我的职位是", e.Title)
}

func main() {
	e := Employee{Person: Person{Name: "王五"}, Title: "工程师"}
	e.Greet()
}
```

</details>
