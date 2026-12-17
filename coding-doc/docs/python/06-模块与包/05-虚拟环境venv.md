# 6.5 虚拟环境（venv）

如果把所有第三方库都装进系统全局 Python，不同项目之间很容易打架（比如项目 A 要 `requests 2.x`，项目 B 要 `requests 3.x`）。**虚拟环境**就是给每个项目建一个**独立文件夹**，各自装各自的库，互不影响：

```mermaid
flowchart TB
    Sys["系统 Python"]
    Sys --> A["项目 A / .venv<br/>requests 2.31"]
    Sys --> B["项目 B / .venv<br/>requests 3.0"]
```

## 标准四步：用 `venv` 管理项目环境

Python 自带 `venv` 模块（Ubuntu 若报 `ensurepip is not available`，先执行 `sudo apt install python3-venv`）。

### 第 1 步：创建虚拟环境

进入项目文件夹，在终端执行：

```bash
python -m venv .venv
```

当前目录会多出一个 `.venv` 文件夹（通用约定名，VS Code 会自动识别）。

### 第 2 步：激活虚拟环境

按你的终端选对应命令：

| 系统 / 终端 | 激活命令 |
| --- | --- |
| Windows（PowerShell） | `.venv\Scripts\Activate.ps1` |
| Windows（cmd） | `.venv\Scripts\activate.bat` |
| macOS / Linux | `source .venv/bin/activate` |

看到提示符前面出现 **`(.venv)`**，才算激活成功：

```text
(.venv) PS D:\myproject>
```

> **PowerShell 报错**：若提示 `因为在此系统上禁止运行脚本`，执行下面命令放行当前用户脚本策略后再重新激活（若公司电脑被锁定，可改用 cmd 运行 `activate.bat`）：
>
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

### 第 3 步：安装依赖（只装进当前 `.venv`）

激活后直接用 `pip` 安装，库只会落进这个项目的 `.venv`，不会污染全局：

```bash
pip install requests
pip list
```

### 第 4 步：退出虚拟环境

```bash
deactivate
```

提示符前的 `(.venv)` 消失，切回系统 Python。

## 用 `requirements.txt` 导出与还原依赖

把项目装过的库生成清单，换电脑或发给同事就能一键还原：

```bash
# 导出（先激活虚拟环境）
pip freeze > requirements.txt

# 另一台电脑：创建并激活 .venv 后按清单安装
pip install -r requirements.txt
```

生成的 `requirements.txt` 内容大概长这样：

```text
certifi==2024.2.2
charset-normalizer==3.3.2
idna==3.6
requests==2.31.0
urllib3==2.2.1
```

## 在 VS Code 里切换虚拟环境

1. 用 VS Code 打开项目文件夹；
2. 按 `Ctrl + Shift + P`（macOS `Command + Shift + P`），搜索 **Python: Select Interpreter**；
3. 选择带 `.venv` 的那个解释器。

## 常见问题速查

| 问题 | 答案 |
| --- | --- |
| `.venv` 要提交到 Git 吗？ | **不要**。在 `.gitignore` 里写 `.venv/`，只提交 `requirements.txt` |
| 环境装乱了怎么办？ | 直接删掉 `.venv`，重建再 `pip install -r requirements.txt` |
| 写个单文件小练习也要建吗？ | 不用；需要装第三方库的项目再建 |

## 本节小结

- 虚拟环境用于隔离不同项目的第三方库版本；
- 四步走：`python -m venv .venv` → 激活（看到 `(.venv)`）→ `pip install` → `deactivate`；
- 分享依赖靠 `requirements.txt`，`.venv/` 不要提交到 Git。

下一节介绍更现代、更快的一站式工具 **`uv`**。
