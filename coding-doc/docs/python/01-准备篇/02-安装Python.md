# 1.2 安装 Python

要在自己电脑上运行 `.py` 文件、安装第三方库，先装好 Python 3（建议 3.10 及以上）。按你的系统选对应步骤。

## Windows 安装

1. 打开 <https://www.python.org/downloads/>，下载 **Python 3.x.x** 安装包。
2. 双击运行，**第一步务必勾选底部的 `Add python.exe to PATH`**，再点 **Install Now**。
3. 按 `Win + R`，输入 `cmd` 回车打开终端，输入下面命令检查版本：

```bash
python --version
```

预期输出（版本号可能不同）：

```text
Python 3.12.12
```

看到 `Python 3.x.x` 就说明装好了。

## macOS 安装

macOS 自带命令可能是旧版，建议装官网新版：

1. 打开 <https://www.python.org/downloads/>，下载 `.pkg` 安装包并一路继续完成安装。
2. 打开终端（`Command + 空格` 搜索 `Terminal`），执行：

```bash
python3 --version
```

预期输出（版本号可能不同）：

```text
Python 3.12.12
```

> macOS 上命令名通常是 `python3`。后文写 `python` 的地方，在 macOS 上换成 `python3` 即可。

## Linux 安装

多数发行版已自带 Python 3，先在终端执行 `python3 --version` 查看；若没有或需要新版本，使用系统包管理器安装（例如 Ubuntu/Debian）：

```bash
sudo apt update && sudo apt install python3 python3-pip python3-venv
```

## 常见问题排查

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `'python' 不是内部或外部命令` | 安装时没勾选 PATH | 重新运行安装包选 **Modify**，勾选 `Add Python to PATH`；或临时用 `py --version` |
| 输入 `python` 弹出微软商店 | 系统占位符抢了命令 | 同上，把 Python 加入 PATH，或先用 `py` 命令 |
| macOS 提示 `command not found: python` | macOS 默认命令是 `python3` | 改用 `python3` |

## 认识交互模式

终端（命令行）是输入文字命令操作电脑的窗口。在终端输入 `python`（macOS 用 `python3`）回车，看到 `>>>` 提示符就进入了 **交互模式**：输入一行，立刻执行一行。

```text
>>> 1 + 1
2
>>> print("hello")
hello
>>> exit()
```

- 交互模式适合临时测试一两行代码；
- 退出交互模式：输入 `exit()` 回车，或按 `Ctrl + Z` 再回车（macOS/Linux 按 `Ctrl + D`）。

正式写程序要写在 `.py` 文件里，下一节直接写第一个程序。
