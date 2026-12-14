# 2.1 变量与常量

> 一句话：学会用 `var`、`:=` 和 `const` 定义变量与常量，掌握零值、多变量赋值、`iota` 与命名规则。

## 知识点 1：声明变量（`var` 与 `:=`）

变量是给存数据的位置起的名字，Go 里**类型写在变量名后面**。常用三种写法：

- `var age int`：只声明不赋值，值为该类型的零值。
- `var score = 95.5`：声明并初始化，类型自动推断（小数默认推断为 `float64`）。
- `city := "北京"`：短声明（省略 `var` 和类型），函数内首选。

```go
package main

import "fmt"

var appName = "记账本"

func main() {
	var age int
	age = 18

	var score = 95.5
	var active bool = true
	city := "北京"

	fmt.Println(appName, age, score, active, city)
	fmt.Printf("%T %T %T %T\n", age, score, active, city)
}
```

运行结果：

```text
记账本 18 95.5 true 北京
int float64 bool string
```

## 知识点 2：短声明的限制

- **只能在函数内使用**；函数外（包级别）必须用 `var`。
- 同一作用域再用 `:=` 时，左边**至少要有一个新变量**；全是已有变量时改用 `=`。
- 在更内层代码块（如 `if` 块，见 2.4 节）里对同名变量用 `:=`，会新建局部变量遮蔽（shadow）外层变量，不会改外层的值。

```go
package main

import "fmt"

var global = "包级变量必须用 var"

func main() {
	a, b := 1, 2
	// a 已存在，但 c 是新变量，所以 := 合法
	a, c := 10, 3
	fmt.Println(global)
	fmt.Println(a, b, c)

	if true {
		// 内部作用域同名变量会遮蔽外层 a，不会修改外层
		a := 99
		fmt.Println("内部 a:", a)
	}
	fmt.Println("外部 a:", a)
}
```

运行结果：

```text
包级变量必须用 var
10 2 3
内部 a: 99
外部 a: 10
```

## 知识点 3：静态类型

Go 是静态类型（static typing，变量类型在编译前就确定）语言：类型一旦确定就不能更改，只能赋同类型的值，写错会在编译阶段报错。

```go
package main

import "fmt"

func main() {
	x := 10
	x = 20
	fmt.Printf("x = %d, 类型 = %T\n", x, x)
}
```

运行结果：

```text
x = 20, 类型 = int
```

## 知识点 4：零值

只声明不赋值时，Go 自动赋予零值（zero value，默认值）：数字 `0`、布尔 `false`、字符串 `""`，指针/切片/map 等引用类型为 `nil`（第三章讲）。

```go
package main

import "fmt"

func main() {
	var i int
	var f float64
	var b bool
	var s string

	fmt.Printf("i=%d f=%v b=%t s=%q\n", i, f, b, s)
}
```

运行结果：

```text
i=0 f=0 b=false s=""
```

:::note
零值安全不代表所有零值都能直接写入。例如 `var m map[string]int` 的零值是 `nil`，直接写 `m["x"] = 1` 会运行时崩溃（panic），详见 3.2 节。
:::

## 知识点 5：多变量声明、交换与 `_` 忽略值

- 可一行声明或赋值多个变量，也支持 `a, b = b, a` 直接交换（先算完右边，再同时写回左边）。
- 接收多返回值（见 2.5 节）时，不需要的值用空白标识符（blank identifier）`_` 忽略。

```go
package main

import "fmt"

// 返回两个数（函数定义见 2.5 节）
func divMod(a, b int) (int, int) {
	return a / b, a % b
}

func main() {
	var x, y int = 10, 20
	a, b := 1, 2
	a, b = b, a // 交换两个变量

	q, _ := divMod(17, 5) // 用 _ 忽略不需要的余数
	fmt.Println(x, y)
	fmt.Println(a, b)
	fmt.Println("商:", q)
}
```

运行结果：

```text
10 20
2 1
商: 3
```

## 知识点 6：常量（`const`）

常量只能是布尔、数字或字符串，值必须在编译期确定，声明后不可修改；多个常量用 `const (...)` 批量声明。

```go
package main

import "fmt"

const Pi = 3.14159

const (
	StatusOK       = 200
	StatusNotFound = 404
)

func main() {
	const greeting = "你好"
	fmt.Println(Pi, StatusOK, StatusNotFound, greeting)
}
```

运行结果：

```text
3.14159 200 404 你好
```

试图修改常量（如 `Pi = 3.1415`）会编译报错：`cannot assign to Pi (neither addressable nor a map index expression)`。

## 知识点 7：`iota` 自动递增枚举

`iota` 只在 `const` 块内有效，从 `0` 开始每行加 `1`（空行和注释不计数）；省略表达式时沿用上一行。用 `_` 可跳过值，也可配合表达式生成序列。

```go
package main

import "fmt"

const (
	Sunday    = iota // 0
	_                // 跳过 1
	Tuesday          // 2
	Wednesday        // 3
)

const (
	_  = iota             // 跳过 0
	KB = 1 << (10 * iota) // 左移运算见 2.3 节
	MB
	GB
)

func main() {
	fmt.Println(Sunday, Tuesday, Wednesday)
	fmt.Println(KB, MB, GB)
}
```

运行结果：

```text
0 2 3
1024 1048576 1073741824
```

## 知识点 8：命名规范与可见性

- 推荐驼峰命名（camelCase）：如 `userName`、`retryLimit`，不用下划线 `user_name`。
- 没有 `public` / `private` 关键字（详见 6.1 节）：**首字母大写**对外公开，**首字母小写**仅本包可见。

```go
package main

import "fmt"

var AppVersion = "1.0.0" // 首字母大写：其他包可访问
var retryLimit = 3       // 首字母小写：仅本包可访问

func main() {
	userName := "小明" // 驼峰命名
	fmt.Println(AppVersion, retryLimit, userName)
}
```

运行结果：

```text
1.0.0 3 小明
```

## 常见错误

**1. 在函数外使用 `:=`**

```go
// ❌ 函数外（包级别）
x := 10
```

```text
syntax error: non-declaration statement outside function body
```

✅ 包级别改为 `var x = 10`。

**2. 变量声明了未使用**

```go
// ❌ 声明后没用
x := 10
```

```text
declared and not used: x
```

✅ 删除变量，或临时写 `_ = x`。

**3. `:=` 左边没有新变量**

```go
// ❌ x 已经声明过
x := 10
x := 20
```

```text
no new variables on left side of :=
```

✅ 重新赋值用 `=`，即 `x = 20`。

**4. 给变量赋不同类型的值**

```go
// ❌ x 已固定为 int
x := 10
x = "hello"
```

```text
cannot use "hello" (untyped string constant) as int value in assignment
```

✅ 保持类型一致（如 `x = 20`），或另起一个 `string` 变量。

## 小结

- 函数内有初值用 `:=`，暂不赋值用 `var x int`，函数外必须用 `var`。
- Go 是静态类型语言，变量类型定好后不能变，声明了必须使用。
- 未赋值的变量自动得到零值（`0` / `false` / `""` / `nil`）。
- 多变量可一次声明或用 `a, b = b, a` 交换，不要的值用 `_` 忽略。
- `const` 定义编译期常量，`iota` 从 `0` 递增，支持 `_` 跳值与表达式。
- 命名用驼峰；首字母大写对外公开，小写仅本包可见。

## 练习

1. 声明 `name`（显式 `string`，值为 `"小红"`）、`age`（短声明，`20`）、`score`（`float64`，不赋初值），用 `Printf` 打印。
2. 定义 `a := 3`、`b := 7`，不用临时变量交换它们并打印。
3. 用 `const` 和 `iota` 跳过 `0`，定义 `V1=10`、`V2=20`、`V3=30` 并打印。

<details>
<summary>参考答案</summary>

```go
package main

import "fmt"

const (
	_  = iota
	V1 = iota * 10
	V2
	V3
)

func main() {
	// 1. 变量声明与零值
	var name string = "小红"
	age := 20
	var score float64
	fmt.Printf("name=%q age=%d score=%v\n", name, age, score)

	// 2. 交换两个变量
	a, b := 3, 7
	a, b = b, a
	fmt.Println(a, b)

	// 3. iota 常量
	fmt.Println(V1, V2, V3)
}
```

</details>
