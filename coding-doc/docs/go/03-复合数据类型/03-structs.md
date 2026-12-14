# 3.3 结构体

> 一句话：用结构体把不同类型的数据打包成一个新类型，学会定义、创建、嵌套、比较和转 JSON。

## 知识点 1：定义与创建结构体

- `type 名称 struct` 定义一个新类型，大括号里每行写“字段名 + 字段类型”（字段首字母大写才对其他包可见，小写只在本包可见）
- 创建的 4 种常见方式：零值声明、字段名初始化（推荐，可只写部分字段）、顺序初始化（必须写全且顺序正确，少用）、`&User{}`（直接得到指针，见 3.4）
- 多行初始化时，最后一行末尾的逗号不能少

```go
package main

import "fmt"

type User struct {
	Name  string
	Age   int
	Score float64
}

func main() {
	var u1 User // 零值：所有字段都是各自类型的零值
	u2 := User{
		Name:  "张三",
		Age:   18,
		Score: 92.5, // 多行写时，末尾逗号不能少
	}
	u3 := User{Name: "李四"}           // 只给部分字段，其余为零值
	u4 := User{"王五", 20, 88.0}       // 顺序初始化（不推荐，字段多易错位）
	u5 := &User{Name: "赵六", Age: 19} // 直接创建结构体指针

	fmt.Println(u1)
	fmt.Println(u2)
	fmt.Println(u3)
	fmt.Println(u4)
	fmt.Println(u5)
}
```

运行结果：

```text
{ 0 0}
{张三 18 92.5}
{李四 0 0}
{王五 20 88}
&{赵六 19 0}
```

## 知识点 2：访问与修改字段

- 用点号 `.` 读取或修改字段；拼错字段名会直接编译报错，比 map 更安全
- 调试时用 `fmt.Printf("%+v\n", u)` 可以连字段名一起打印，`%v` 只打印值
- 结构体本身没有 nil 陷阱，零值直接可用；但如果字段是 map、切片或指针，零值仍是 `nil`（往 nil map 写入照样 panic，需先 `make`）

```go
package main

import "fmt"

type Student struct {
	Name  string
	Age   int
	Score float64
}

func main() {
	s := Student{Name: "张三", Age: 18, Score: 90}
	fmt.Println(s.Name)
	s.Score = 95.5

	fmt.Printf("%v\n", s)  // 只打印值
	fmt.Printf("%+v\n", s) // 带字段名打印
}
```

运行结果：

```text
张三
{张三 18 95.5}
{Name:张三 Age:18 Score:95.5}
```

## 知识点 3：结构体是值类型

- 赋值和传参都会把整个结构体**拷贝一份**（浅拷贝：基本类型字段各改各的；如果字段是切片、map 或指针，仍共享底层数据）
- 想让函数修改原结构体，参数要写指针 `*Student`，调用时传 `&s`（原理见 3.4）

```go
package main

import "fmt"

type Student struct {
	Name string
	Age  int
}

func birthdayByValue(s Student) {
	s.Age++ // 改的是拷贝
}

func birthdayByPtr(s *Student) {
	s.Age++ // 通过指针改到原件
}

func main() {
	a := Student{Name: "张三", Age: 18}
	b := a // 拷贝一份
	b.Name = "李四"
	fmt.Println(a.Name, b.Name)

	birthdayByValue(a)
	fmt.Println("值传参后:", a.Age)

	birthdayByPtr(&a)
	fmt.Println("指针传参后:", a.Age)
}
```

运行结果：

```text
张三 李四
值传参后: 18
指针传参后: 19
```

## 知识点 4：结构体切片与 map

- 实战里常用 `[]Student` 和 `map[string]Student`；字面量里的元素类型名可以省略，直接写 `{...}`
- 遍历切片时，`for _, s := range students` 里的 `s` 是**元素拷贝**，改它不影响原切片；要修改必须用下标 `students[i]`

```go
package main

import "fmt"

type Student struct {
	Name  string
	Score int
}

func main() {
	students := []Student{
		{Name: "张三", Score: 90},
		{Name: "李四", Score: 75},
	}

	for _, s := range students {
		s.Score = 100 // 改的是拷贝，原切片不变
	}
	fmt.Println("range 值修改后:", students[0].Score)

	for i := range students {
		students[i].Score += 5 // 通过下标修改原件
	}
	fmt.Println("下标修改后:", students[0].Score, students[1].Score)

	byID := map[string]Student{
		"1001": {Name: "张三", Score: 95},
	}
	fmt.Println(byID["1001"].Name)
}
```

运行结果：

```text
range 值修改后: 90
下标修改后: 95 80
张三
```

## 知识点 5：匿名结构体

只用一次、没必要起名字的临时结构，可以直接写 `struct{ 字段 }{ 值 }`。写表驱动测试时很常见（见 6.2）。

```go
package main

import "fmt"

func main() {
	point := struct {
		X, Y int
	}{X: 10, Y: 20}

	fmt.Printf("%+v\n", point)
}
```

运行结果：

```text
{X:10 Y:20}
```

## 知识点 6：结构体嵌套与匿名嵌入

- 具名嵌套：字段类型是另一个结构体，用 `u.Addr.City` 逐层访问
- 匿名嵌入（embedding）：只写类型名、不写字段名，内层字段会“提升”到外层，可以直接 `e.Name` 访问（写 `e.Person.Name` 也可以）
- Go 没有 class 和继承，用这种“组合”方式复用字段和行为（第四章讲方法时会大量用到）

```go
package main

import "fmt"

type Address struct {
	City string
}

type Person struct {
	Name string
	Addr Address // 具名嵌套
}

type Employee struct {
	Person  // 匿名嵌入（只写类型）
	Company string
}

func main() {
	e := Employee{
		Person: Person{
			Name: "张三",
			Addr: Address{City: "北京"},
		},
		Company: "某科技公司",
	}

	fmt.Println(e.Name, e.Person.Name) // 字段提升，两种写法等价
	fmt.Println(e.Addr.City, e.Company)
}
```

运行结果：

```text
张三 张三
北京 某科技公司
```

## 知识点 7：结构体比较（`==`）

- 当所有字段都是可比较类型（数字、字符串、布尔、数组、指针等）时，同类型结构体可以直接用 `==`、`!=` 比较
- 只要包含切片、map、函数这类不可比较字段，结构体就不能用 `==`（编译报错）；此时需逐字段比较，切片可用 `slices.Equal`（Go 1.21+）

```go
package main

import (
	"fmt"
	"slices"
)

type Point struct {
	X, Y int
}

type Profile struct {
	Name string
	Tags []string
}

func main() {
	p1 := Point{X: 1, Y: 2}
	p2 := Point{X: 1, Y: 2}
	p3 := Point{X: 1, Y: 3}
	fmt.Println(p1 == p2, p1 == p3)

	a := Profile{Name: "张三", Tags: []string{"go", "web"}}
	b := Profile{Name: "张三", Tags: []string{"go", "web"}}
	fmt.Println(a.Name == b.Name && slices.Equal(a.Tags, b.Tags))
}
```

运行结果：

```text
true false
true
```

## 知识点 8：结构体标签与 JSON 序列化

- 在字段后用反引号写结构体标签（tag），如 `` `json:"name"` ``，告诉 `encoding/json` 序列化/反序列化时使用的键名
- 只有**首字母大写**的字段才会被 `encoding/json` 读写，小写字段会被静默忽略
- `json.Marshal` 把结构体转成 JSON 字节切片，`json.Unmarshal` 解析回结构体（第二个参数传 `&u2` 是为了把结果写回 `u2`，见 3.4；更多标准库见 6.3）

```go
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	Name   string `json:"name"`
	Age    int    `json:"age"`
	secret string // 首字母小写，转 JSON 时会被忽略
}

func main() {
	u := User{Name: "张三", Age: 18, secret: "隐藏信息"}

	data, err := json.Marshal(u)
	if err != nil {
		fmt.Println("序列化失败:", err)
		return
	}
	fmt.Println(string(data))

	var u2 User
	if err := json.Unmarshal(data, &u2); err != nil {
		fmt.Println("反序列化失败:", err)
		return
	}
	fmt.Printf("%+v\n", u2)
}
```

运行结果：

```text
{"name":"张三","age":18}
{Name:张三 Age:18 secret:}
```

:::tip
`json.Marshal` 和 `json.Unmarshal` 要求字段首字母大写；如果转 JSON 后发现少了字段，先检查字段名是不是小写了。
:::

## 常见错误

**1. 多行初始化末尾漏写逗号**

```go
package main

type User struct {
	Name string
	Age  int
}

func main() {
	u := User{
		Name: "张三",
		Age:  18
	}
	_ = u
}
```

报错：

```text
# command-line-arguments
./main.go:11:12: syntax error: unexpected newline in composite literal; possibly missing comma or }
```

✅ 在 `Age: 18` 后面补上逗号 `,`。

**2. 按顺序初始化少写了字段**

```go
package main

type User struct {
	Name string
	Age  int
}

func main() {
	u := User{"张三"}
	_ = u
}
```

报错：

```text
# command-line-arguments
./main.go:9:20: too few values in struct literal of type User
```

✅ 改用字段名初始化：`User{Name: "张三"}`。

**3. 对包含切片字段的结构体用 `==` 比较**

```go
package main

import "fmt"

type Profile struct {
	Tags []string
}

func main() {
	a := Profile{Tags: []string{"go"}}
	b := Profile{Tags: []string{"go"}}
	fmt.Println(a == b)
}
```

报错：

```text
# command-line-arguments
./main.go:12:14: invalid operation: a == b (struct containing []string cannot be compared)
```

✅ 逐字段比较，切片字段用 `slices.Equal(a.Tags, b.Tags)`。

**4. 结构体零值里的 map 字段未初始化就写入**

```go
package main

type User struct {
	Name   string
	Scores map[string]int
}

func main() {
	var u User
	u.Scores["math"] = 90
}
```

报错：

```text
panic: assignment to entry in nil map
```

✅ 写入前先 `u.Scores = make(map[string]int)`。

## 小结

- `type Name struct` 定义结构体；首字母大写字段对外可见，小写字段仅本包可见
- 创建优先用字段名初始化，零值 `var u User` 直接可用（但内部 map/指针字段仍为 `nil`）
- 点号读写字段，拼错即编译报错；`%+v` 可带字段名打印
- 结构体是值类型：赋值、传参、`for range` 变量都是拷贝，改原件要传指针或用下标 `students[i]`
- 匿名嵌入实现字段提升，Go 用组合替代继承
- 全部字段可比较时才能用 `==`；JSON 序列化用 `` `json:"..."` `` 标签且字段必须大写开头

## 练习

1. 定义结构体 `Book`（字段 `Title string`、`Price float64`），创建一本零值书并赋值为《Go 入门》、59.5，用 `%+v` 打印。
2. 创建包含两本书的 `[]Book` 切片，用下标循环把每本书价格统一打 8 折后打印。
3. 给 `Book` 加上 `json` 标签（`title`、`price`），序列化成 JSON 字符串并打印。

<details>
<summary>参考答案</summary>

```go
package main

import (
	"encoding/json"
	"fmt"
)

type Book struct {
	Title string  `json:"title"`
	Price float64 `json:"price"`
}

func main() {
	// 1
	var b Book
	b.Title = "Go 入门"
	b.Price = 59.5
	fmt.Printf("%+v\n", b)

	// 2
	books := []Book{
		{Title: "Go 入门", Price: 50},
		{Title: "Go 进阶", Price: 80},
	}
	for i := range books {
		books[i].Price *= 0.8
	}
	fmt.Println(books)

	// 3
	data, err := json.Marshal(b)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(string(data))
}
```

</details>
