# 6.3 pip 与第三方库

除了自带的标准库，开发者还发布了大量**第三方库**（爬虫、Excel、数据分析、AI 等）。`pip` 是 Python 自带的包管理工具，用来安装、卸载和查看它们。

## 常用命令（在系统终端执行）

```bash
pip install requests            # 安装最新版
pip install requests==2.31.0    # 安装指定版本
pip install --upgrade requests  # 升级
pip list                        # 查看已安装的库
pip uninstall requests          # 卸载
```

**两个最高频坑**：

1. **不要在 `>>>` 交互模式里输 `pip install`**，会报 `SyntaxError`；要在 **系统终端** 里运行。
2. **Windows 提示 `'pip' 不是内部或外部命令`，或装完仍报 `No module named`**：改用 `python -m pip` 前缀，确保使用的是当前 Python 自带的 pip：

```bash
python -m pip install requests
```

> Linux 上若报 `externally-managed-environment`，说明系统禁止直接改全局 Python；先按下一节创建并激活虚拟环境再装库。

## 国内加速：换镜像源

默认从国外下载可能很慢，用清华镜像源：

```bash
# 方式 1：临时使用（只对当前命令生效）
python -m pip install requests -i https://pypi.tuna.tsinghua.edu.cn/simple

# 方式 2：永久配置（推荐）
python -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

## 实战：安装并使用 requests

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

预期输出（长度会随网页更新变化）：

```text
200
51234
```

## 常用第三方库速查

| 库名 | 用途 |
| --- | --- |
| `requests` | 发 HTTP 请求、爬虫入门 |
| `pandas` | 数据分析、处理 CSV / Excel |
| `openpyxl` | 读写 Excel `.xlsx` 文件 |
| `matplotlib` | 绘制折线图、柱状图等 |
| `pillow` | 图片处理（安装名 `pillow`，代码里 `import PIL`） |
| `fastapi` / `flask` / `django` | Web 后端与接口开发 |

用到哪个再装哪个，不用提前全装。

## 报错 `No module named 'xxx'` 怎么排查

1. 确认库有没有安装：`python -m pip list`；
2. 没装就执行 `python -m pip install xxx`；
3. 装了还报错，多半是电脑装了多个 Python（比如装到 A、用 B 运行）：统一用 `python -m pip install xxx` 安装，再用同一个 `python` 运行（VS Code 右下角可核对当前解释器）。

## 本节小结

- `pip` 命令在**系统终端**执行，不在 `>>>` 里执行
- 推荐用 `python -m pip install 库名`，避开多版本 Python 和 PATH 问题
- 国内下载慢就配清华镜像源
- 遇到 `ModuleNotFoundError: No module named 'xxx'` 先检查库是否装在当前解释器里
