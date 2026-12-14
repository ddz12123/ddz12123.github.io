# 3.4 指针

> 一句话：指针存的是变量的地址，学会用 `&` 和 `*` 在函数里真正修改原数据，并避开 nil 指针崩溃。

## 知识点 1：为什么需要指针

- Go 的函数传参默认是**值传递**（复制一份），函数里改参数不影响外面的变量
- 把变量的地址（指针）传进去，函数才能顺着地址改到原件

```go
package main

import "fmt"

func addVal(n int) {
	n++ // 改的是拷贝
}

func addPtr(n *int) {
	*n++ // 顺着地址改到原件
}

func main() {
	x := 10
	addVal(x)
	fmt.Println("值传递后:", x)

	addPtr(&x)
	fmt.Println("指针传递后:", x)
}
```

运行结果：

```text
值传递后: 10
指针传递后: 11
```

## 知识点 2：`&` 取地址与 `*` 解引用

- `&x`（取地址）：得到变量 `x` 的内存地址，类型是 `*T`
- `*p`（解引用）：顺着指针 `p` 里的地址访问原变量，可读可写
- 区分 `*` 的两种用法：写在类型里是“指针类型”（`var p *int`），写在变量前是“解引用”（`*p = 99`）

```go
package main

import "fmt"

func main() {
	x := 10
	p := &x // p 存放 x 的地址

	fmt.Printf("类型: %T\n", p)
	fmt.Println("地址:", p)
	fmt.Println("解引用:", *p)

	*p = 99 // 顺着地址改掉 x
	fmt.Println("改后的 x:", x)
}
```

运行结果（`地址:` 后的十六进制数每次运行可能不同）：

```text
类型: *int
地址: 0x2d6d4560e050
解引用: 10
改后的 x: 99
```

## 知识点 3：结构体指针与自动解引用

- 实际开发中，指针最常用于结构体（改原件或避免大结构体拷贝）
- 通过结构体指针访问字段时，Go 会**自动解引用**：`p.Name` 等价于 `(*p).Name`
- 在函数里 `return &u` 返回局部变量的指针在 Go 里完全安全，垃圾回收会自动管理内存（第四章的构造函数常用这种写法）
- 呼应 3.2：如果 map 的值是指针（如 `map[string]*User`），就能直接 `m["a"].Age++`

```go
package main

import "fmt"

type User struct {
	Name string
	Age  int
}

func newUser(name string, age int) *User {
	u := User{Name: name, Age: age}
	return &u // 返回局部变量指针完全安全
}

func birthday(u *User) {
	u.Age++ // 自动解引用，等价于 (*u).Age++
}

func main() {
	p := newUser("张三", 18)
	fmt.Println(p.Name, (*p).Name)

	birthday(p)
	fmt.Println(p.Age)

	users := map[string]*User{"a": p}
	users["a"].Age++
	fmt.Println(users["a"].Age)
}
```

运行结果：

```text
张三 张三
19
20
```

## 知识点 4：`new(T)` 与 `&T{}`

- `new(T)`：分配一个零值 `T` 并返回它的指针 `*T`
- `&T{}`：用字面量创建结构体（或数组）并直接返回指针，可以顺手填初始字段
- 创建结构体指针优先用 `&T{...}`；`new(int)` 这类基本类型零值指针偶尔会用到

```go
package main

import "fmt"

type User struct {
	Name string
	Age  int
}

func main() {
	p1 := new(User)                  // 零值 User 的指针
	p2 := &User{}                    // 效果与 new(User) 相同
	p3 := &User{Name: "张三", Age: 18} // 可直接初始化字段

	n := new(int) // 指向零值 0 的 *int
	*n = 42

	fmt.Printf("%+v\n", *p1)
	fmt.Printf("%+v\n", *p2)
	fmt.Printf("%+v\n", *p3)
	fmt.Println(*n)
}
```

运行结果：

```text
{Name: Age:0}
{Name: Age:0}
{Name:张三 Age:18}
42
```

## 知识点 5：指针的零值 `nil`

- 只声明未赋值的指针是 `nil`，不指向任何变量
- 对 `nil` 指针解引用会立刻触发 panic（见“常见错误”），不确定时先用 `if p != nil` 判断

```go
package main

import "fmt"

func main() {
	var p *int
	fmt.Println("p == nil:", p == nil)

	if p != nil {
		fmt.Println(*p)
	} else {
		fmt.Println("p 是空指针，跳过解引用")
	}

	x := 7
	p = &x
	if p != nil {
		fmt.Println("解引用:", *p)
	}
}
```

运行结果：

```text
p == nil: true
p 是空指针，跳过解引用
解引用: 7
```

## 知识点 6：指针与切片、map 的关系

切片和 map 在赋值、传参时本身就共享底层数据，一般不需要再写 `*[]int` 或 `*map[string]int`；只有基本类型、数组、结构体想在函数里被修改（或结构体很大）时，才需要用指针。

```go
package main

import "fmt"

type User struct {
	Name string
}

func changeSlice(s []int) {
	s[0] = 99 // 不传指针也能改元素
}

func changeMap(m map[string]int) {
	m["a"] = 99 // 不传指针也能改键值
}

func changeUser(u *User) {
	u.Name = "李四" // 结构体需要传指针
}

func main() {
	s := []int{1, 2, 3}
	m := map[string]int{"a": 1}
	u := User{Name: "张三"}

	changeSlice(s)
	changeMap(m)
	changeUser(&u)

	fmt.Println(s, m, u)
}
```

运行结果：

```text
[99 2 3] map[a:99] {李四}
```

:::tip
Go **没有指针运算**（不能写 `p++`），也不允许在普通代码里把整数强转成指针，比 C 语言安全得多。
:::

## 常见错误

**1. 解引用 nil 指针**

```go
package main

import "fmt"

func main() {
	var p *int
	fmt.Println(*p)
}
```

报错：

```text
panic: runtime error: invalid memory address or nil pointer dereference
```

✅ 先给 `p` 赋值，或在解引用前判断 `if p != nil`。

**2. 对字面量或常量取地址**

```go
package main

import "fmt"

func main() {
	p := &42
	fmt.Println(p)
}
```

报错：

```text
# command-line-arguments
./main.go:6:8: invalid operation: cannot take address of 42 (untyped int constant)
```

✅ 字面量和常量没有可取的地址，先存进变量再取：`x := 42; p := &x`。

**3. 尝试进行指针运算**

```go
package main

import "fmt"

func main() {
	x := 10
	p := &x
	p++
	fmt.Println(p)
}
```

报错：

```text
# command-line-arguments
./main.go:8:2: invalid operation: p++ (non-numeric type *int)
```

✅ Go 不支持指针运算；要给指向的值加 1，写 `*p++`。

**4. 函数需要指针却传了值**

```go
package main

func addOne(n *int) {
	*n++
}

func main() {
	x := 10
	addOne(x)
}
```

报错：

```text
# command-line-arguments
./main.go:9:9: cannot use x (variable of type int) as *int value in argument to addOne
```

✅ 调用时加上取地址符：`addOne(&x)`。

## 小结

- 指针存的是变量的地址；传值复制数据，传指针才能改到原件
- `&x` 取地址得到 `*T`，`*p` 解引用读写原变量；类型里的 `*` 表示指针类型，变量前的 `*` 表示解引用
- 结构体指针访问字段会自动解引用（`p.Name` 等价于 `(*p).Name`），返回局部变量的指针安全且常用
- 创建结构体指针优先用 `&T{...}`，也可用 `new(T)` 分配零值指针
- 指针零值是 `nil`，解引用前不确定就先判 `p != nil`
- 切片和 map 天然共享，不用再套指针；不能对字面量/常量取地址，Go 没有指针运算

## 练习

1. 写函数 `swap(a, b *int)`，交换两个 `int` 变量的值并在 `main` 中验证。
2. 写函数 `safeValue(p *int) int`：如果 `p` 是 `nil` 返回 `0`，否则返回 `*p`。
3. 用 `&User{...}` 创建一个 `User` 指针，通过 `p.Age = 20` 修改年龄后打印 `*p`。

<details>
<summary>参考答案</summary>

```go
package main

import "fmt"

type User struct {
	Name string
	Age  int
}

func swap(a, b *int) {
	*a, *b = *b, *a
}

func safeValue(p *int) int {
	if p == nil {
		return 0
	}
	return *p
}

func main() {
	// 1
	x, y := 1, 2
	swap(&x, &y)
	fmt.Println(x, y)

	// 2
	var empty *int
	fmt.Println(safeValue(empty), safeValue(&x))

	// 3
	p := &User{Name: "张三", Age: 18}
	p.Age = 20
	fmt.Printf("%+v\n", *p)
}
```

</details>
