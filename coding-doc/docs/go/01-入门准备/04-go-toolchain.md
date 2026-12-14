# 1.4 Go 命令与模块初识

日常开发主要通过 `go` 命令完成，形式为 **go + 动词 + 对象**，例如 `go run main.go`。

## 常用命令速览

| 命令 | 作用 | 使用频率 |
|------|------|---------|
| `go run main.go` | 编译并立即运行（不留下文件） | ⭐⭐⭐⭐⭐ |
| `go build` | 编译，生成可执行文件 | ⭐⭐⭐⭐ |
| `go mod init 名字` | 初始化一个新模块（新项目第一步） | ⭐⭐⭐⭐ |
| `go mod tidy` | 自动整理依赖（该下的下，没用的删） | ⭐⭐⭐⭐ |
| `go get 包地址` | 下载第三方库 | ⭐⭐⭐ |
| `go test` | 运行测试 | ⭐⭐⭐ |
| `go fmt ./...` | 格式化当前项目所有代码 | ⭐⭐⭐ |
| `go vet ./...` | 静态检查，找出可疑代码 | ⭐⭐ |
| `go version` | 查看 Go 版本 | ⭐ |
| `go env` | 查看 Go 环境配置 | ⭐ |

## go run 与 go build 的区别

| 命令 | 编译产物去哪 | 什么时候用 |
|------|------------|-----------|
| `go run main.go` | 临时目录，用完即删 | 开发调试，快速看结果 |
| `go build` | 当前目录，生成可执行文件 | 交付部署，要一个能拷走的程序 |

`go run .` 直接运行当前目录的包（`.` 表示当前目录），包内多个 `.go` 文件一起编译，**推荐写法**，不用指定文件名。

## 模块（Module）

**模块 = 一个项目 + 它的依赖清单。**

### go.mod：依赖清单

执行 `go mod init hello` 时，Go 创建 `go.mod` 文件：

```text
module hello

go 1.22
```

| 行 | 含义 |
|----|------|
| `module hello` | 模块名。个人练习随便起；正式项目通常用仓库地址，如 `module github.com/yourname/yourproject` |
| `go 1.22` | 这个项目使用的 Go 版本 |

### 添加第三方依赖：go get

代码里用到了别人写的库时：

```bash
go get github.com/fatih/color    # 下载一个能打印彩色文字的库
```

`go.mod` 会自动多出一行依赖记录（require 为固定关键字，后跟库地址和版本号）：

```text
module hello

go 1.22

require github.com/fatih/color v1.16.0
```

同时生成 `go.sum` 文件，记录依赖的校验和，防止被篡改。**这两个文件不要手改、不要删除**：改依赖用 `go get` / `go mod tidy` 等命令（`go.mod` 本身用 `go mod edit` 是官方支持的操作，但手改版本号很容易把项目弄坏）；提交代码时两个文件一起带上。

### 体验第三方库

```go
package main

import "github.com/fatih/color"

func main() {
    color.Red("这行字是红色的！")
    color.Green("这行字是绿色的！")
}
```

```bash
go mod tidy   # 自动下载代码中用到的依赖
go run .
```

遇到依赖相关的报错，先跑一遍 `go mod tidy`（扫描代码，缺失的依赖自动下载、未用的自动删除），多数问题能解决。

### 下载的依赖存在哪

所有下载的第三方库缓存在 `GOPATH/pkg/mod` 里，**全部项目共用**，同一依赖在磁盘上只存一份。Go 项目目录里没有 Python 的 .venv、前端的 node_modules：`go.mod` 只是一张清单，库本体在全局缓存里（见 1.2 节）。

### go get 与 go install 的区别

| 命令 | 用途 | 结果 |
|------|------|------|
| `go get 包地址` | 给**当前项目**添加依赖 | 写进 go.mod |
| `go install 包地址@版本` | 把一个命令行工具装到 `GOPATH/bin`，供**全局使用** | 得到一个全局可用的工具 |

```bash
go install golang.org/x/tools/cmd/goimports@latest   # 装一个自动整理 import 的工具
```

## 新项目的标准开局

固定三步：

1. 创建目录并进入（分两行执行最稳妥；Windows PowerShell 5.1 不支持 `&&` 连接符，PowerShell 7、cmd、macOS/Linux 可以）：

   ```bash
   mkdir myproject
   cd myproject
   ```

2. `go mod init myproject` —— 初始化模块，生成 go.mod
3. 新建 `main.go`，开始写代码

## 代码格式化与检查

`./...` 表示当前目录连同所有子目录。

```bash
go fmt ./...   # 把所有代码格式化成官方标准格式
go vet ./...   # 静态检查，找出可疑代码（比如格式化占位符用错）
```

VS Code + Go 扩展在保存文件时会自动格式化，一般不用手动跑 `go fmt`。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| `no required module provides package ...` | 代码 import 了包，但 go.mod 里没有依赖记录 | 运行 `go mod tidy`，或按报错提示 `go get` |
| 手改 go.mod 里的版本号、删除 go.sum | 用普通文本编辑的习惯硬改配置文件 | 改依赖一律用 `go get`/`go mod tidy`/`go mod edit` 命令，go.sum 别删；提交代码时两个文件一起带上 |
| 混淆 go get 与 go install | 两者用途不同 | `go get` 装项目依赖；`go install` 装全局命令行工具 |
| 依赖下载失败 | GOPROXY 未配置国内镜像 | 见 1.2 节的 GOPROXY 配置 |

## 本节小结

- 日常主力命令就三个：`go run .` 开发跑、`go build` 出交付物、`go mod tidy` 整理依赖
- 模块 = 项目 + 依赖清单；清单是 `go.mod`、校验账本是 `go.sum`——都不手编、不删除，提交 git 时一起带上
- `go get` 给**当前项目**装依赖（写进 go.mod）；`go install` 装**全局命令行工具**（进 GOPATH/bin），别搞混
- 新项目标准开局三步：建目录 → `go mod init 名字` → 写 main.go
