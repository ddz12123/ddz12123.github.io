# 6.4 pip 与第三方库

标准库解决的是通用需求；遇到爬虫、Excel、数据分析、Web 开发等场景，就需要安装开发者发布好的**第三方库**。`pip` 是 Python 自带的包管理工具。

## 先记住一个通用写法

推荐统一加上 **`python -m`** 前缀执行 `pip`，而不是直接敲 `pip`：

```bash
python -m pip install requests            # 安装最新版
python -m pip install requests==2.31.0    # 安装指定版本
python -m pip install --upgrade requests  # 升级
python -m pip list                        # 查看已安装的库
python -m pip uninstall requests          # 卸载
```

**为什么要加 `python -m`？**

1. 避免 Windows 提示 `'pip' 不是内部或外部命令`；
2. 电脑上装了多个 Python 时，能保证库一定装进你当前运行 `python` 的那个环境里。

> **高频坑**：`pip` 命令要在**系统终端**（PowerShell / cmd / Terminal）里运行，**不要**输在 `>>>` 交互模式里，否则报 `SyntaxError`。
>
> Linux 上若报 `externally-managed-environment`，说明系统禁止直接改全局 Python，请先按下一节创建并激活虚拟环境。

## 国内加速：换清华镜像源

默认从国外服务器下载可能很慢，可以切到清华镜像源：

```bash
# 临时使用（仅当前这一条命令生效）
python -m pip install requests -i https://pypi.tuna.tsinghua.edu.cn/simple

# 永久配置（推荐，之后不用每次加 -i）
python -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

## 快速验证：安装并使用 `requests`

在终端安装：

```bash
python -m pip install requests
```

新建 `demo.py` 在本地运行（需联网）：

```python
import requests

resp = requests.get("https://www.python.org")
print(resp.status_code)   # 200 表示请求成功
print(len(resp.text))     # 网页 HTML 长度
```

预期输出（长度随网页更新变化）：

```text
200
51234
```

## 常用第三方库速查

用到哪个再装哪个，不用提前全装：

| 库名 | 用途 |
| --- | --- |
| `requests` | 发 HTTP 请求、爬虫入门 |
| `pandas` | 数据分析、处理 CSV / Excel |
| `openpyxl` | 读写 Excel `.xlsx` 文件 |
| `matplotlib` | 绘制折线图、柱状图等图表 |
| `pillow` | 图片处理（安装名 `pillow`，代码里 `import PIL`） |
| `fastapi` / `flask` / `django` | Web 后端与接口开发 |

## 报错 `ModuleNotFoundError: No module named 'xxx'` 排查

按顺序查 3 步：

1. 看装没装：`python -m pip list`；
2. 没装就补装：`python -m pip install xxx`；
3. 装了还报错，说明“**装库的 Python**”和“**跑代码的 Python**”不是同一个——统一用 `python -m pip install xxx` 安装，再用同一个 `python` 运行（VS Code 可在右下角核对当前解释器）。

## 本节小结

- 在**系统终端**运行 `python -m pip install 库名`，别在 `>>>` 里输；
- 下载慢就配清华镜像源；
- 装完仍报 `No module named`，检查是不是多版本 Python 装错了环境。

下一节学**虚拟环境 `venv`**，给每个项目准备互不干扰的依赖空间。
