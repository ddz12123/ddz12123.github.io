# 1.2 安装 Go 开发环境

> 一句话：装好 Go、配好国内代理和编辑器，跑通一段小程序确认环境可用。

## 知识点 1：下载并安装 Go

打开官网下载**最新稳定版**（本教程示例基于 Go 1.22+，建议直接装新版）：

- 官网：https://go.dev/dl/
- 国内镜像（官网慢时用）：https://golang.google.cn/dl/

按系统选一种方式安装：

### Windows

1. 下载 `go1.xx.x.windows-amd64.msi`。
2. 双击运行，一路“下一步”（默认装在 `C:\Program Files\Go`，安装器会自动配好环境变量）。

### macOS

- 方式一：下载 `darwin-arm64.pkg`（Apple 芯片）或 `darwin-amd64.pkg`（Intel 芯片），双击安装。
- 方式二：用 Homebrew 安装：

```bash
brew install go
```

### Linux

先下载再解压（把版本号换成你下载的最新稳定版）：

```bash
wget https://go.dev/dl/go1.27.3.linux-amd64.tar.gz
ls -lh go*.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.27.3.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

## 知识点 2：验证安装

重新打开终端（Windows 用 PowerShell 或 CMD），执行：

```bash
go version
```

运行结果（以本机为例，版本号随安装包变化）：

```text
go version go1.27.3 windows/amd64
```

能看到版本号，说明 Go 已经装好。

## 知识点 3：配置国内代理与查看 `go env`

`go env` 用来查看 Go 的全部环境配置。国内网络下载第三方库容易超时，先设置国内代理（`-w` 表示永久写入配置）：

```bash
go env -w GOPROXY=https://goproxy.cn,direct
go env GOPROXY
```

运行结果：

```text
https://goproxy.cn,direct
```

另外两个最常看到的变量，**用默认值即可，不要手动乱改**：

```bash
go env GOROOT GOPATH GOPROXY
```

- `GOROOT`：Go 的安装目录（Windows 默认 `C:\Program Files\Go`，macOS/Linux 通常是 `/usr/local/go`），不要把自己的代码放进去。
- `GOPATH`：第三方库缓存（`pkg/mod`）和全局工具（`bin`）所在目录（Windows 默认在用户目录的 `go` 文件夹，macOS/Linux 通常是 `~/go`）。
- `GOPROXY`：下载第三方库的地址，国内用户设为 `https://goproxy.cn,direct`。

:::note
现代 Go 使用 Go Modules 管理项目，代码可以放在硬盘任意目录，**不需要**按老教程把代码放进 `GOPATH/src` 或配置 `GO111MODULE`。
:::

## 知识点 4：配置 VS Code

1. 下载并安装 VS Code：https://code.visualstudio.com/
2. 打开左侧扩展面板，搜索 `Go`，安装 Google 官方发布的 **Go** 扩展。
3. 打开任意 `.go` 文件，若右下角提示安装 `gopls` 等工具，点击 **Install All** 等它装完。

装好后会提供代码补全、错误提示、保存自动格式化和点击跳转定义。如果习惯用 IDE，也可以选 JetBrains GoLand。

## 知识点 5：跑一个最小测试确认装好了

找个学习目录（例如 `go-learn`），新建 `main.go`：

```go
package main

import (
	"fmt"
	"runtime"
)

func main() {
	fmt.Println("安装成功，当前版本：", runtime.Version())
}
```

在 `main.go` 所在目录运行：

```bash
go run main.go
```

运行结果：

```text
安装成功，当前版本： go1.27.3
```

看到这行输出，环境就全部准备好了。下一节（1.3）会逐行解释这段代码。

## 常见错误

**1. 终端提示找不到 `go` 命令**

Windows 显示“不是内部或外部命令”，macOS/Linux 显示 `command not found`。

✅ Windows 先关闭并重开终端（不行就重启电脑）；Linux 确认 `~/.bashrc` 或 `~/.zshrc` 里已加入 `/usr/local/go/bin` 并重新 `source`。

**2. 下载依赖或 VS Code 工具超时**

默认的 `GOPROXY` 指向国外服务器。

✅ 执行 `go env -w GOPROXY=https://goproxy.cn,direct`，再用 `go env GOPROXY` 确认已生效。

**3. 把代码放进 `GOROOT` 或 `GOPATH/src`**

这是过时做法，容易引起权限或模块报错。

✅ 单独建一个普通文件夹（如 `D:\go-learn` 或 `~/go-learn`）放代码。

## 小结

- 去官网或国内镜像下载最新稳定版，安装后用 `go version` 验证。
- 国内用户务必执行 `go env -w GOPROXY=https://goproxy.cn,direct`。
- `GOROOT` 是安装目录、`GOPATH` 是缓存与工具目录，都保持默认即可。
- 编辑器推荐 VS Code + 官方 Go 扩展，装好后点 **Install All**。
- 代码放在任意普通目录，用 `go run main.go` 跑通测试程序即安装完成。

## 练习

1. 在终端运行 `go version` 和 `go env GOPROXY`，确认输出版本号与代理地址。
2. 在你的学习目录建一个 `main.go`，把输出文字改成 `"我的 Go 环境已就绪"` 并用 `go run main.go` 运行。

<details>
<summary>参考答案</summary>

```go
package main

import "fmt"

func main() {
	fmt.Println("我的 Go 环境已就绪")
}
```

</details>
