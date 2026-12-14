# 1.2 安装 Python

安装 Python，并用终端验证。按操作系统选择对应部分。

## Windows 安装

1. 打开 <https://www.python.org/downloads/>，点击 **Download Python 3.x.x**（安装官网最新版；版本过旧会与教程报错不一致）。
2. 双击安装包，第一个界面**勾选底部的 `Add python.exe to PATH`**，再点 **Install Now**，等待完成。
3. 按 `Win + R` 输入 `cmd` 回车打开终端，执行：

```bash
python --version
```

输出形如 `Python 3.12.4` 即安装成功。

提示 `python 不是内部或外部命令` 表示未勾选 Add to PATH：重新运行安装包选 **Modify**，勾选 `Add Python to PATH` 即可；也可先用启动器命令 `py --version`。输入 `python` 弹出微软商店同样是未加入 PATH 的表现。

## macOS 安装

系统自带 Python 版本较旧，安装官网新版：

1. 打开 <https://www.python.org/downloads/> 下载 macOS 安装包，双击 `.pkg` 一路继续装完。
2. 打开终端（聚焦搜索 Terminal），执行：

```bash
python3 --version
```

macOS 上命令是 `python3` 而非 `python`，后文命令名按此替换。

## 终端

终端（Terminal / 命令行）是以文本命令操作系统的方式。打开方法：Windows 用 `Win + R` 输入 `cmd`；macOS 用聚焦搜索打开 Terminal。

## 交互模式

终端输入 `python`（macOS 输 `python3`）回车进入交互模式，提示符为 `>>>`，输入一行立即执行一行：

```text
>>> 1 + 1
2
>>> print("hello")
hello
```

输入 `exit()` 回车退出。
