# 6.1 包与模块管理

> 一句话：学会把代码拆到多个文件、多个包里，并引入第三方库。

本节只用一个小项目 `myapp`，一步步加东西。先建目录并初始化：

## 知识点 1：包与模块

- **包（package）**：一个目录下的所有 `.go` 文件，是代码组织的基本单位。
- **模块（module）**：一个项目，由根目录的 `go.mod` 定义，里面可以有很多包。

```bash
mkdir myapp
cd myapp
go mod init myapp
```

```text
go: creating new go.mod: module myapp
```

生成的 `go.mod`：

```text
module myapp

go 1.27.3
```

- `module myapp`：模块名，后面 import 本项目的包时要用。
- `go 1.27.3`：你本机的 Go 版本，你的数字可能不同。

## 知识点 2：同一个包可以有多个文件

同一目录下的文件必须写相同的 `package` 名；同包之间互相调用**不用 import**。

`main` 是特殊包名：只有 `package main` 的包能编译成可执行程序，`func main` 是入口。

```go
// greet.go
package main

func greet(name string) string {
	return "你好，" + name
}
```

```go
// main.go
package main

import "fmt"

func main() {
	fmt.Println(greet("小明")) // greet 在 greet.go 里，直接用
}
```

多文件项目用 `go run .` 运行（`.` 表示当前目录这个包）：

```text
你好，小明
```

## 知识点 3：子目录就是子包，大写开头才能被外部使用

在 `myapp` 下建 `calc/calc.go`：

```go
// calc/calc.go
package calc

// Version 首字母大写：包外可见
const Version = "v1"

// Add 首字母大写：包外可见
func Add(a, b int) int {
	return a + b
}

// double 首字母小写：只有 calc 包内部能用
func double(n int) int {
	return n * 2
}
```

- 包名 = 目录名（约定，请遵守）。
- **首字母大写 = 公开，小写 = 私有**。函数、变量、常量、类型、结构体字段都适用。
- 使用时写 `包名.标识符`，如 `calc.Add`。

## 知识点 4：import 路径 = 模块名 + 目录

`calc` 在模块根目录下的 `calc/`，所以导入路径是 `myapp/calc`。

```go
// main.go
package main

import (
	"fmt"

	"myapp/calc"
)

func main() {
	fmt.Println(greet("小明"))
	fmt.Println(calc.Add(1, 2), calc.Version)
}
```

```text
你好，小明
3 v1
```

import 习惯分三组、空行隔开：标准库 / 第三方 / 本项目（`gofmt` 不强制，但大家都这么写）。

## 知识点 5：导入别名与空白导入

- 别名：`str "strings"`，之后用 `str.ToUpper`（包名太长或重名时用）。
- 空白导入：`_ "myapp/plugin"`，只执行该包的 `init`，不使用它的任何内容（数据库驱动常这么用）。

先建一个 `plugin/plugin.go`（下一节讲 `init`）：

```go
// plugin/plugin.go
package plugin

import "fmt"

func init() {
	fmt.Println("plugin 的 init")
}
```

## 知识点 6：init 函数

包里的 `func init()` 无参数无返回值，**包被导入时自动执行一次，早于 main**。

顺序：被导入的包先 init（多个包按导入路径排序），最后是 main 包自己的 `init`，然后才是 `main()`。

给 `calc` 也加一个 `init`（`calc.go` 顶部补 `import "fmt"`）：

```go
func init() {
	fmt.Println("calc 的 init")
}
```

## 知识点 7：internal 目录

名为 `internal` 的目录是“内部包”：**只有 internal 的父目录之下的代码能导入它**，别人导入会编译失败。

建 `internal/secret/secret.go`：

```go
// internal/secret/secret.go
package secret

func Token() string {
	return "abc123"
}
```

到这里，项目完整了：

```text
myapp/
├── go.mod
├── main.go
├── greet.go
├── calc/
│   └── calc.go
├── plugin/
│   └── plugin.go
└── internal/
    └── secret/
        └── secret.go
```

最终的 `main.go`：

```go
package main

import (
	"fmt"
	str "strings" // 别名：之后用 str. 代替 strings.

	"myapp/calc"
	"myapp/internal/secret"
	_ "myapp/plugin" // 空白导入：只为执行它的 init
)

func init() {
	fmt.Println("main 的 init")
}

func main() {
	fmt.Println(greet("小明"))                  // 来自同包的 greet.go，无需 import
	fmt.Println(calc.Add(1, 2), calc.Version) // 包名.标识符
	fmt.Println(str.ToUpper("go"))
	fmt.Println(secret.Token())
}
```

运行 `go run .`：

```text
calc 的 init
plugin 的 init
main 的 init
你好，小明
3 v1
GO
abc123
```

前三行就是 init 的执行顺序：先 `calc`、`plugin`，再 `main` 的 `init`，最后才是 `main()` 里的输出。

internal 的限制：如果有个 `calc/internal/hidden` 包，位于 `myapp` 根的 `main.go` 去导入它，会报错：

```text
main.go:8:2: use of internal package myapp/calc/internal/hidden not allowed
```

（它只允许 `calc/` 之下的代码导入；根目录的 `internal/secret` 则整个模块都能用。）

## 知识点 8：引入第三方依赖

`go get 包路径` 下载依赖并写进 `go.mod`。以 `go-humanize`（把字节数转成易读文字）为例：

```bash
go get github.com/dustin/go-humanize
```

```text
go: downloading github.com/dustin/go-humanize v1.1.0
go: added github.com/dustin/go-humanize v1.1.0
```

在 `main.go` 里导入并使用：

```go
import "github.com/dustin/go-humanize"

fmt.Println(humanize.Bytes(82854982))
```

```text
83 MB
```

整理依赖用 `go mod tidy`：自动补上缺的、删掉没用的，提交代码前跑一次。此时 `go.mod` 变成：

```text
module myapp

go 1.27.3

require github.com/dustin/go-humanize v1.1.0
```

常用命令：

| 命令 | 作用 |
|------|------|
| `go get 包路径` | 添加依赖 |
| `go get 包路径@v1.2.3` | 指定版本 |
| `go mod tidy` | 补缺删多，整理依赖 |
| `go list -m all` | 列出所有依赖 |

`go.mod` 和 `go.sum`（依赖校验和）都不要手改，提交 git 时一起带上。

:::tip
国内下载慢可设置代理：`go env -w GOPROXY=https://goproxy.cn,direct`
:::

## 知识点 9：包不能循环依赖

`a` 导入 `b`，`b` 又导入 `a`，编译直接失败：

```go
// a/a.go
package a

import "cycle/b"

func A() string { return b.B() }
```

```go
// b/b.go
package b

import "cycle/a"

func B() string { return a.A() }
```

`go build ./...` 报错：

```text
package cycle/a
	imports cycle/b from a.go
	imports cycle/a from b.go: import cycle not allowed
```

解决：把双方共用的部分抽到第三个包，让 a、b 都依赖它。

## 常见错误

**1. 多文件项目用 `go run main.go`**

❌ 只编译了 main.go，没带上同包的 greet.go：

```text
# command-line-arguments
.\main.go:17:14: undefined: greet
```

✅ 用 `go run .`。

**2. 调用小写（私有）标识符**

❌ `calc.double(1)`：

```text
.\main.go:21:19: undefined: calc.double
```

✅ 想让外部用，就改成大写开头 `Double`。

**3. 用相对路径导入**

❌ `import "./calc"`：

```text
main.go:7:2: "./calc" is relative, but relative import paths are not supported in module mode
```

✅ 写成 `import "myapp/calc"`（模块名 + 目录）。

## 小结

- 包 = 一个目录；模块 = 一个项目（`go.mod`）。
- 同包多文件直接互调，用 `go run .` 运行。
- 导入路径 = 模块名 + 目录；大写开头公开，小写私有。
- `init` 在导入时自动执行，先被导入的包，后 main；`_` 导入只为触发 `init`。
- `internal` 限制导入范围；包之间不能循环依赖。
- `go get` 加依赖，`go mod tidy` 整理，`go.mod` / `go.sum` 不手改。

## 练习

1. 在 `myapp` 里新建 `strutil` 包，写一个导出函数 `Reverse(s string) string`，在 `main` 里调用。
2. 给 `strutil` 再加一个私有函数，在 `main` 里尝试调用，看看报什么错。

<details>
<summary>参考答案</summary>

```go
// strutil/strutil.go
package strutil

func Reverse(s string) string {
	r := []rune(s) // 用 rune 才能正确处理中文
	for i, j := 0, len(r)-1; i < j; i, j = i+1, j-1 {
		r[i], r[j] = r[j], r[i]
	}
	return string(r)
}

func secret() {} // 私有：main 里写 strutil.secret() 会报 undefined: strutil.secret
```

```go
// main.go 里
import "myapp/strutil"

fmt.Println(strutil.Reverse("你好 Go")) // oG 好你
```

</details>
