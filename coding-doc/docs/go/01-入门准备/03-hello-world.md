# 1.3 第一个程序 Hello World

> 一句话：写出并运行第一个 Go 程序，看懂每一行，学会用 `fmt` 打印内容。

## 知识点 1：创建项目并运行

在终端执行（目录名随意）：

```bash
mkdir hello
cd hello
go mod init hello
```

`go mod init hello` 会生成 `go.mod` 文件，声明“这个项目叫 hello”（详见 1.4）：

```text
go: creating new go.mod: module hello
```

在 `hello` 目录下新建 `main.go`：

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, World!")
	fmt.Println("你好，Go！")
	fmt.Println("a", "b", 123)
}
```

运行：

```bash
go run .
```

运行结果：

```text
Hello, World!
你好，Go！
a b 123
```

- `go run .` 表示“编译并运行当前目录的程序”；`go run main.go` 也行，运行指定文件。
- `Println` 可传多个参数，用空格隔开，最后自动换行。

## 知识点 2：逐行解释

```go
package main            // ① 这个文件属于 main 包

import "fmt"            // ② 导入标准库的 fmt 包

func main() {           // ③ main 函数：程序入口
	fmt.Println("你好")  // ④ 调用 fmt 包的 Println 函数
}
```

- ① `package main`：每个 Go 文件第一行必须声明所属的包（package，代码的分组单位）。`main` 包是特殊的，表示“这是可以直接运行的程序”。
- ② `import "fmt"`：导入 `fmt` 包（format，格式化输入输出）。要用别的包的功能，必须先导入。
- ③ `func main()`：定义名为 `main` 的函数（func 即 function）。程序从它开始执行，一个程序有且只有一个。
- ④ `包名.函数名(参数)`：调用别的包里的函数，如 `fmt.Println(...)`。
- Go 不需要行尾分号；代码块用 `{}` 包裹，缩进只是格式。

## 知识点 3：编译成可执行文件

`go run` 编译后立即运行，不留文件，适合开发。要得到可分发的程序，用 `go build`：

```bash
go build
```

当前目录会生成可执行文件（Windows 为 `hello.exe`，macOS/Linux 为 `hello`），直接运行，不需要安装 Go：

```bash
# Windows
.\hello.exe

# macOS / Linux
./hello
```

运行结果：

```text
Hello, World!
你好，Go！
a b 123
```

## 知识点 4：Printf 格式化输出

`Println` 只能原样输出。要把变量嵌进文字里，用 `Printf`：字符串里写**占位符**，后面按顺序给值。`Printf` 不会自动换行，要自己写 `\n`。

| 占位符 | 含义 |
|--------|------|
| `%d` | 整数 |
| `%s` | 字符串 |
| `%.2f` | 小数，保留 2 位 |
| `%v` | 任意值的默认格式 |
| `%+v` | 结构体时同时显示字段名 |
| `%T` | 值的类型 |
| `%%` | 输出一个 `%` |

```go
package main

import "fmt"

type User struct {
	Name string
	Age  int
}

func main() {
	name := "小明"
	age := 18
	score := 95.5
	u := User{"小明", 18}

	fmt.Printf("%s 今年 %d 岁\n", name, age)
	fmt.Printf("分数：%.2f\n", score)
	fmt.Printf("%v\n", u)
	fmt.Printf("%+v\n", u)
	fmt.Printf("%T %T %T %T\n", name, age, score, u)
	fmt.Printf("%v %v\n", []int{1, 2, 3}, true)
	fmt.Printf("100%%\n")
}
```

运行结果：

```text
小明 今年 18 岁
分数：95.50
{小明 18}
{Name:小明 Age:18}
string int float64 main.User
[1 2 3] true
100%
```

不确定用什么占位符时，用 `%v` 基本都能输出；调试时想看类型，用 `%T`。

## 知识点 5：编译错误长什么样

Go 的编译错误格式是 `文件:行:列: 原因`。“导入了不用”和“声明了不用”都是**错误**，不是警告：

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	x := 10
	fmt.Println("hi")
}
```

运行结果：

```text
# command-line-arguments
.\main.go:5:2: "os" imported and not used
.\main.go:9:2: declared and not used: x
```

读法：`main.go` 第 5 行第 2 列，`os` 导入了没用；第 9 行，`x` 声明了没用。删掉或用上即可。

## 常见错误

**1. 左大括号 `{` 另起一行**

```go
// ❌
func main()
{
	fmt.Println("hi")
}
```

```text
.\main.go:6:1: syntax error: unexpected semicolon or newline before {
```

✅ `{` 必须和 `func main()` 在同一行。

**2. 函数名首字母小写**

```go
// ❌
fmt.println("hi")
```

```text
.\main.go:7:6: undefined: fmt.println (but have Println)
```

✅ 别的包里能被外部使用的名字都首字母大写：`fmt.Println`。

**3. 可运行程序的包名不是 main**

```go
// ❌ 文件第一行
package lib
```

```text
package command-line-arguments is not a main package
```

✅ 要运行的程序必须写 `package main`。

**4. 没有 `go.mod` 就 `go run .`**

```text
go: go.mod file not found in current directory or any parent directory; see 'go help modules'
```

✅ 先执行 `go mod init 项目名`；或直接 `go run main.go`。

## 小结

- 程序骨架：`package main` → `import` → `func main()`。
- `go run .` 开发时运行，`go build` 生成可执行文件。
- `Println` 自动换行并用空格分隔；`Printf` 用 `%d %s %v` 等占位符，需自己加 `\n`。
- 导入不用、变量不用，都是编译错误；`{` 不能另起一行。
- 编译错误格式 `文件:行:列: 原因`，按行号去改。

## 练习

1. 新建项目，用 `Println` 打印你的名字和所在城市各一行。
2. 用 `Printf` 输出：`我叫 XX，身高 1.75 米`（姓名用 `%s`，身高用 `%.2f`）。
3. 故意写一个没用到的变量，观察报错，再修好它。

<details>
<summary>参考答案</summary>

```go
package main

import "fmt"

func main() {
	fmt.Println("小明")
	fmt.Println("北京")

	name := "小明"
	height := 1.75
	fmt.Printf("我叫 %s，身高 %.2f 米\n", name, height)
}
```

第 3 题：`x := 1` 单独一行会报 `declared and not used: x`，删掉或用 `fmt.Println(x)` 即可。

</details>
