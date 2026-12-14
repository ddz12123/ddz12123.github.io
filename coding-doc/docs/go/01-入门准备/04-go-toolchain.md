# 1.4 Go 命令与模块初识

> 一句话：掌握最常用的 `go` 命令，看懂 `go.mod`，学会管理依赖、检查代码、跑测试和安装工具。

## 知识点 1：初始化模块与认识 `go.mod`

**模块（module）**就是一个 Go 项目加上它的依赖清单。新项目固定三步开局（Windows PowerShell 5.1 不支持 `&&`，分两行写最稳妥）：

```bash
mkdir demo
cd demo
go mod init demo
```

运行结果：

```text
go: creating new go.mod: module demo
```

此时目录里多出一个 `go.mod` 文件，内容如下：

```text
module demo

go 1.27.3
```

- `module demo`：模块名。本地练习随便起；正式项目通常写仓库地址（如 `github.com/你的名字/项目名`）。
- `go 1.27.3`：该项目使用的 Go 版本（随你本机版本而定）。

## 知识点 2：运行与编译（`go run`、`go build`）

在 `demo` 目录新建两个文件，演示多文件一起编译。

`main.go`：

```go
package main

import "fmt"

func main() {
	fmt.Println("2 + 3 =", Add(2, 3))
}
```

`math.go`：

```go
package main

// Add 返回两个整数的和
func Add(a, b int) int {
	return a + b
}
```

开发时用 `go run .`（`.` 表示当前目录，会把当前包内所有 `.go` 文件一起编译运行，不留可执行文件）：

```bash
go run .
```

运行结果：

```text
2 + 3 = 5
```

交付部署时用 `go build`，成功时无输出，当前目录会生成可执行文件（Windows 为 `demo.exe`，macOS/Linux 为 `demo`）：

```bash
go build

# Windows 运行
.\demo.exe

# macOS / Linux 运行
./demo
```

运行结果：

```text
2 + 3 = 5
```

## 知识点 3：格式化与静态检查（`go fmt`、`go vet`）

`go fmt` 把代码统一改成 Go 官方格式。假设有个排版混乱的 `main.go`：

```go
package main
import "fmt"
func main(){
x:=1
  y:=2
fmt.Println(x+y)
}
```

执行 `go fmt main.go`（检查整个项目用 `go fmt ./...`，`./...` 表示当前目录及所有子目录）：

```bash
go fmt main.go
```

输出被改写的文件名：

```text
main.go
```

改写后的 `main.go`（VS Code 装好 Go 扩展后保存时会自动做这一步）：

```go
package main

import "fmt"

func main() {
	x := 1
	y := 2
	fmt.Println(x + y)
}
```

`go vet` 做静态检查，找出能编译但明显可疑的写法。例如把字符串传给 `%d`：

```go
package main

import "fmt"

func main() {
	name := "小明"
	fmt.Printf("你好，%d\n", name)
}
```

这段代码能跑，但会输出乱掉的 `你好，%!d(string=小明)`。执行 `go vet main.go`：

```bash
go vet main.go
```

运行结果：

```text
main.go:7:23: fmt.Printf format %d has arg name of wrong type string
```

把 `%d` 改成 `%s` 后再执行 `go vet main.go`，没有输出、退出码为 `0`，表示没发现问题；运行输出 `你好，小明`。

## 知识点 4：添加与整理依赖（`go get`、`go mod tidy`）

新建一个 `colortest` 目录并执行 `go mod init colortest`，写入 `main.go`（使用第三方彩色输出库）：

```go
package main

import "github.com/fatih/color"

func main() {
	color.Green("你好，彩色文字！")
}
```

用 `go get` 添加依赖（需联网且已按 1.2 配好 `GOPROXY`）：

```bash
go get github.com/fatih/color
```

运行结果（版本号随时间更新，本地未缓存的包会显示 `downloading`）：

```text
go: downloading github.com/fatih/color v1.19.0
go: downloading golang.org/x/sys v0.42.0
go: added github.com/fatih/color v1.19.0
go: added github.com/mattn/go-colorable v0.1.14
go: added github.com/mattn/go-isatty v0.0.20
go: added golang.org/x/sys v0.42.0
```

此时 `go.mod` 中新增了 `require` 块（`// indirect` 表示间接依赖；刚 `go get` 完直接依赖也可能暂时标着 `// indirect`）：

```text
module colortest

go 1.27.3

require (
	github.com/fatih/color v1.19.0 // indirect
	github.com/mattn/go-colorable v0.1.14 // indirect
	github.com/mattn/go-isatty v0.0.20 // indirect
	golang.org/x/sys v0.42.0 // indirect
)
```

接着执行 `go mod tidy`，它会自动扫描代码，补齐缺失的依赖、删掉没用到的依赖，并把直接依赖和间接依赖分开（成功时无输出）：

```bash
go mod tidy
```

整理后的 `go.mod`：

```text
module colortest

go 1.27.3

require github.com/fatih/color v1.19.0

require (
	github.com/mattn/go-colorable v0.1.14 // indirect
	github.com/mattn/go-isatty v0.0.20 // indirect
	golang.org/x/sys v0.42.0 // indirect
)
```

同时目录里会多出 `go.sum`（依赖校验和，防止文件被篡改）。运行程序：

```bash
go run .
```

运行结果（在支持彩色的终端里会显示为绿色）：

```text
你好，彩色文字！
```

:::tip
下载的依赖统一缓存在 `GOPATH/pkg/mod`，所有项目共用，不会像 `node_modules` 那样塞满项目目录。不要手动修改或删除 `go.sum`，提交 Git 时把 `go.mod` 和 `go.sum` 一起带上。
:::

## 知识点 5：运行测试（`go test`）

回到 `demo` 目录，新建 `math_test.go`（测试文件名以 `_test.go` 结尾，测试函数以 `Test` 开头，详见 6.2）：

```go
package main

import "testing"

func TestAdd(t *testing.T) {
	got := Add(2, 3)
	want := 5
	if got != want {
		t.Fatalf("Add(2, 3) = %d; 期望 %d", got, want)
	}
}
```

运行测试（`-v` 会打印每条测试的详情；耗时每次可能不同）：

```bash
go test
go test -v
```

运行结果：

```text
PASS
ok  	demo	2.056s
=== RUN   TestAdd
--- PASS: TestAdd (0.00s)
PASS
ok  	demo	0.300s
```

## 知识点 6：安装可执行工具（`go install`）

`go install` 会编译 `main` 包并把生成的可执行文件放进 `GOPATH/bin`（若设置了 `GOBIN` 则放进 `GOBIN`）。在 `demo` 目录执行：

```bash
go install .
```

成功时无输出，`GOPATH/bin` 中会多出 `demo.exe`（macOS/Linux 为 `demo`），直接运行它同样输出 `2 + 3 = 5`。

装第三方命令行工具时要带上版本号，例如：

```bash
go install golang.org/x/tools/cmd/goimports@latest
```

记住和 `go get` 的区别：`go get` 给**当前项目**加依赖（改 `go.mod`）；`go install` 装**全局命令行工具**（放进 `GOPATH/bin`）。

## 常见错误

**1. 没有 `go.mod` 就执行 `go run .`**

```text
go: go.mod file not found in current directory or any parent directory; see 'go help modules'
```

✅ 先执行 `go mod init 项目名`，或改用 `go run main.go`。

**2. 代码 `import` 了第三方库，但没下载依赖**

```text
main.go:3:8: no required module provides package github.com/fatih/color; to add it:
	go get github.com/fatih/color
```

✅ 按提示执行 `go get 包地址`，或直接跑 `go mod tidy` 自动补齐。

**3. 混淆 `go get` 和 `go install`**

❌ 用 `go get` 装命令行工具，或用 `go install` 加项目依赖库。

✅ 项目依赖用 `go get` / `go mod tidy`；命令行工具用 `go install 包地址@latest`。

## 小结

- 新项目开局：`mkdir` → `cd` → `go mod init 模块名`，生成 `go.mod`。
- 开发用 `go run .`，交付用 `go build`，部署或装工具用 `go install`。
- `go fmt ./...` 统一格式，`go vet ./...` 检查可疑代码，`go test -v` 跑测试。
- `go get` 添加项目依赖，`go mod tidy` 自动整理 `go.mod` 和 `go.sum`。
- `go.mod` 和 `go.sum` 别手改或删除，提交 Git 时一起带上。

## 练习

1. 在 `demo` 目录的 `math.go` 里加一个 `Mul(a, b int) int` 函数，在 `math_test.go` 里加 `TestMul` 测试 `Mul(3, 4)` 是否等于 `12`，再运行 `go test -v`。
2. 把 `demo` 目录里的代码故意改乱缩进，运行 `go fmt ./...` 观察文件变化。
3. 运行 `go vet ./...` 和 `go mod tidy`，确认都无报错输出。

<details>
<summary>参考答案</summary>

第 1 题在 `math.go` 和 `math_test.go` 中分别追加：

```go
func Mul(a, b int) int {
	return a * b
}
```

```go
func TestMul(t *testing.T) {
	if got := Mul(3, 4); got != 12 {
		t.Fatalf("Mul(3, 4) = %d; 期望 12", got)
	}
}
```

运行 `go test -v` 会看到 `--- PASS: TestMul (0.00s)`。

</details>
