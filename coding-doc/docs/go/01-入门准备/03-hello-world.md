# 1.3 第一个程序 Hello World

第一个 Go 程序包含四步：`go mod init` 初始化模块、编写 `main.go`、`go run` 运行、`go build` 编译成可执行文件。

## 创建项目

打开终端，进入学习目录，执行：

```bash
mkdir hello        # 创建 hello 目录
cd hello           # 进入这个目录
go mod init hello  # 初始化一个名叫 hello 的 Go 模块
```

执行后目录里多出一个 `go.mod` 文件，内容大概是：

```text
module hello    ← 模块名：这个项目叫 hello

go 1.22         ← 这个项目用哪个版本的 Go 编译（数字以你本机 go version 的输出为准）
```

`go.mod` 声明该目录是一个名叫 hello 的 Go 模块。**正式项目开始前执行一次 `go mod init`**：只跑单个文件时 `go run main.go` 不强制要模块；用到第三方库、或用 `go run .` 包模式运行时，没有 `go.mod` 会报 `go.mod file not found`（细节见 1.4 节）。

## 编写代码

在 `hello` 目录下新建文件 `main.go`：

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
    fmt.Println("你好，Go 语言！")
}
```

## 运行程序

在终端执行：

```bash
go run main.go
```

输出：

```text
Hello, World!
你好，Go 语言！
```

## 逐行说明

| 代码 | 这行在干什么 |
|------|------|
| `package main` | **包声明**。每个源文件必须以包声明表明自己属于哪个包（包声明之前可以有注释）；`main` 是一个特殊的包名，表示"这是一个可以直接运行的程序"（而不是给别人调用的库） |
| `import "fmt"` | **导入包**。`fmt` 是 Go 标准库中负责**格式化输入输出**的包（fmt = format），打印内容到屏幕就靠它 |
| `func main() {` | **主函数**。`func` 是定义函数的关键字；`main` 函数是程序的**入口**，程序运行时从这里开始执行。一个可执行程序必须有且只有一个 `main` 函数 |
| `fmt.Println("Hello, World!")` | 调用 `fmt` 包里的 `Println` 函数（Print line，打印并换行），把引号里的文字输出到屏幕 |
| `fmt.Println("你好，Go 语言！")` | 同上，再打印一行 |
| `}` | 函数体结束。Go 用大括号 `{}` 包裹代码块，**不用**像 Python 那样靠缩进 |

调用其他包的函数统一为 `包名.函数名(参数)`：

```go
fmt.Println("Hello")        // Hello
fmt.Println("a", "b", 123)  // a b 123 —— 逗号隔开多个内容，打印时用空格分隔
```

## 编译成可执行文件

`go run` 是"编译 + 立即运行"，编译产物放在临时目录用完即删，适合开发调试。得到可分发的程序用 `go build`：

```bash
go build
```

执行后在当前目录生成可执行文件（Windows 上是 `hello.exe`，macOS/Linux 上是 `hello`）。直接运行：

```bash
# Windows
.\hello.exe

# macOS / Linux
./hello
```

该文件**不需要安装 Go 环境**就能在同类系统上运行（见 1.1 节）。

## 四条硬性规范

### 左大括号不能另起一行

正确写法：

```go
func main() {
}
```

错误写法（编译报错 `unexpected semicolon or newline before {`）：

```go
// ❌ 编译错误：{ 单独占一行
func main()
{
}
```

### 导入了的包必须使用，声明了的变量必须使用

```go
import "fmt"   // 如果代码里没用到 fmt，编译直接报错
```

这不是警告，是**错误**，程序无法运行。Go 强制保持代码干净，未使用的导入和变量应删掉。

### 不需要写分号

行尾不用写 `;`，编译器会自动处理。

### 代码格式是统一的

执行 `gofmt -w main.go`（或在 VS Code 里保存文件）会自动把代码格式化成官方风格。

## 新手常见坑

| 报错信息 | 原因 | 解决 |
|---------|------|------|
| `go: go.mod file not found in current directory or any parent directory` | 没执行 `go mod init` 就用包模式运行（`go run .` / `go build`） | 在项目目录执行 `go mod init 项目名` |
| `"fmt" imported and not used`（旧版本文案 `imported and not used: "fmt"`） | 导入了包但没用 | 删掉没用到的 import |
| `declared and not used: x` | 声明了变量但没用 | 删掉或使用这个变量 |
| `syntax error: non-declaration statement outside function body` | 代码写在了函数外面 | 语句要写在 `func` 里面 |
| `unexpected semicolon or newline before {` | `{` 另起一行了（换行处被自动补了分号） | `{` 放到行尾 |

## 本节小结

- `go mod init 项目名` 是每个 Go 项目的第一步，它生成记录模块信息的 `go.mod`
- `go run` 开发调试用（编译完立刻运行），`go build` 交付用（生成可独立运行的可执行文件）
- `package main` + `func main()` 是程序入口，一个可执行程序必须有且只有一个
- "导入了没用、声明了没用"在 Go 是**编译错误**
