# 1.2 安装 Go 开发环境

安装 Go 即安装三部分内容：**编译器**（把代码翻译成机器码）、**标准库**（官方自带的常用代码）、**go 命令**（命令行工具）。本教程适用于 Go 1.22 及以上版本。

## 下载与安装

- 官网：<https://go.dev/dl/>
- 国内镜像（官网慢时用）：<https://golang.google.cn/dl/>

下载**最新稳定版**即可。2.4 节用到的 range 整数语法从 Go 1.22 才有，低于该版本会编译报错。

### Windows

1. 下载 `go1.xx.x.windows-amd64.msi` 安装包
2. 双击运行，一路"下一步"（默认安装到 `C:\Program Files\Go`）
3. 安装程序会自动配置好环境变量

### macOS

方式一：下载 `go1.xx.x.darwin-arm64.pkg`（Apple 芯片）或 `darwin-amd64.pkg`（Intel 芯片），双击安装。

方式二：用 Homebrew：

```bash
brew install go
```

### Linux

```bash
# 先把压缩包下载好（版本号换成最新的），确认下载成功后再删旧版解压，顺序别反（下载失败时旧版还在）
wget https://go.dev/dl/go1.22.5.linux-amd64.tar.gz
ls -lh go*.tar.gz    # 能列出压缩包才算下载成功
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.22.5.linux-amd64.tar.gz

# 把 go 加入 PATH（写入 ~/.bashrc 或 ~/.zshrc）
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

## 验证安装

打开终端（Windows 上用 PowerShell 或 CMD），输入：

```bash
go version
```

输出版本号说明安装成功，例如：

```text
go version go1.22.5 windows/amd64
```

> 出现"不是内部或外部命令"/"command not found"：环境变量没配置好。Windows 用户重启一下终端（或电脑）再试；Linux 用户检查 PATH 是否包含 `/usr/local/go/bin`。

## 三个必须认识的配置变量

`go env` 打印全部配置项，其中三个必须认识。

### GOROOT：Go 的安装目录

GOROOT 存放编译器和标准库源码：

```bash
go env GOROOT
# Windows 通常是 C:\Program Files\Go
# macOS/Linux 通常是 /usr/local/go
```

**GOROOT 由安装程序自动设好，永远不要手动改它，也不要把代码放进去**。现代 Go 不需要手动配置 GOROOT 环境变量。

### GOPATH：依赖缓存与工具目录

GOPATH 存放下载的依赖和安装的工具，默认在用户目录下：

```bash
go env GOPATH
# Windows：C:\Users\你的用户名\go
# macOS/Linux：~/go
```

内部结构：

```text
~/go
├── pkg/mod/    ← 下载的所有第三方库缓存在这（全部项目共用，不会重复下载）
└── bin/        ← go install 安装的命令行工具放这
```

2016 年以前（Go Modules 出现之前）的 Go 要求把代码放进 `GOPATH/src` 才能编译；Go 1.11~1.12 推出 Modules 时曾用 `GO111MODULE` 开关切换老模式与模块模式。要求把代码放进 GOPATH/src、配置 GO111MODULE 的教程是老教程，直接跳过。

现代 Go（1.16+）用 **Go Modules** 管理项目：代码可放在任意目录，每个项目靠 `go.mod` 记录依赖（1.4 节）。今天的 GOPATH 只作依赖缓存和工具目录，默认值即可，**不需要配置**。

### GOPROXY：依赖下载源（中国大陆用户必改）

Go 下载第三方库默认访问国外服务器，国内网络经常连不上。换成国内代理（`-w` 表示把配置写入 Go 设置，一次配置永久生效）：

```bash
go env -w GOPROXY=https://goproxy.cn,direct
```

配置完验证：

```bash
go env GOPROXY
# 输出 https://goproxy.cn,direct 即生效
```

### 三个变量汇总

| 变量 | 是什么 | 你要做什么 |
|------|--------|-----------|
| `GOROOT` | Go 的安装目录 | 什么都不做，别碰 |
| `GOPATH` | 依赖缓存 + 工具目录 | 什么都不做，默认就好 |
| `GOPROXY` | 依赖下载源 | 国内用户改成 goproxy.cn |

## 安装编辑器：VS Code

1. 下载安装 VS Code：<https://code.visualstudio.com/>
2. 打开 VS Code，点左侧扩展图标，搜索 **Go**，安装 Go Team at Google 出品的官方扩展
3. 打开一个 `.go` 文件时，右下角会提示安装 `gopls` 等工具，点击 **Install All**，等待安装完成

装好后可使用代码自动补全、保存时自动格式化、错误实时提示、点击跳转到定义。

其他选择：JetBrains 的 **GoLand** 是最强的 Go IDE（收费，学生免费）；Vim/Neovim 也有 Go 插件。

## 创建学习目录

```bash
# Windows (PowerShell)
mkdir D:\go-learn
cd D:\go-learn

# macOS / Linux
mkdir ~/go-learn
cd ~/go-learn
```

用 VS Code 打开该目录，后面的学习代码放这里。

## 安装自查清单

1. `go version` —— 能打印出版本号，如 `go version go1.22.5 windows/amd64`
2. `go env GOPROXY` —— 国内用户确认输出为 `https://goproxy.cn,direct`
3. `go env GOPATH` —— 记住该目录，第三方库缓存在它的 `pkg/mod` 里

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| `go` 不是内部或外部命令 / `command not found` | 环境变量未生效或 PATH 缺失 | Windows 重启终端（或电脑）再试；Linux 检查 PATH 是否含 `/usr/local/go/bin` |
| 国内下载依赖超时或失败 | 默认 GOPROXY 指向国外服务器 | `go env -w GOPROXY=https://goproxy.cn,direct` |
| 跟着老教程把代码放进 `GOPATH/src`、配置 `GO111MODULE` | 2016 年前的旧规范，已废弃 | 现代 Go 用 Modules，代码放哪都行，这类教程直接跳过 |
| 手动修改 GOROOT 或把代码放进 GOROOT | 误解 GOROOT 的用途 | GOROOT 是安装目录，由安装程序管理，不要碰 |

## 本节小结

- 从官网下载安装包，安装后用 `go version` 验证
- 三大环境变量：`GOROOT`（安装目录，别碰）、`GOPATH`（依赖缓存，默认就好）、`GOPROXY`（国内用户务必改成 goproxy.cn）
- "把代码放 GOPATH/src" 是老教程的标志，现代 Go 用 Modules，代码随便放
- 编辑器选 VS Code + Go 官方扩展
