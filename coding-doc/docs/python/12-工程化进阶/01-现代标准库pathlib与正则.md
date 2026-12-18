# 12.1 现代标准库：pathlib 与正则表达式

> 涉及本地磁盘读写的 `Path` 示例请复制到本地 `.py` 文件运行；纯内存的 `PurePosixPath` 与 `re` 示例可直接在网页运行。

## 1. `pathlib`：替代繁琐的 `os.path`

以前拼接路径、取扩展名、查文件要导 `os` 和 `os.path`，写出一堆 `os.path.join(os.path.dirname(...), ...)`。Python 3.4+ 提供的 **`pathlib.Path`** 用面向对象的方式把路径变成对象，直接用 `/` 拼接，清爽得多。

### 路径拆解与拼接（纯内存可运行）

```python live_py title=PurePosixPath路径拆解与拼接
from pathlib import PurePosixPath

p = PurePosixPath("project") / "data" / "report_2026.csv"
print("完整路径:", p)
print("文件名:", p.name)
print("主干名:", p.stem)
print("扩展名:", p.suffix)
print("父目录:", p.parent)
print("换扩展名:", p.with_suffix(".json"))
```

预期输出：

```text
完整路径: project/data/report_2026.csv
文件名: report_2026.csv
主干名: report_2026
扩展名: .csv
父目录: project/data
换扩展名: project/data/report_2026.json
```

### 磁盘操作常用方法（本地运行）

```python
from pathlib import Path

base = Path("demo_dir")
base.mkdir(parents=True, exist_ok=True)    # 递归创建目录，已存在不报错

note = base / "hello.txt"
note.write_text("你好，pathlib！\n", encoding="utf-8")

if note.exists():
    print("内容:", note.read_text(encoding="utf-8").strip())

# 查找目录下所有 .txt 文件（rglob 递归查找子目录）
print("找到文件:", [p.name for p in base.rglob("*.txt")])
```

常用操作速查（新 vs 旧）：

| 需求 | 旧式 `os.path` | 现代 `pathlib.Path` |
| --- | --- | --- |
| 拼接路径 | `os.path.join(a, "b", "c.txt")` | `Path(a) / "b" / "c.txt"` |
| 判断存在 | `os.path.exists(p)` | `p.exists()` |
| 建多级目录 | `os.makedirs(p, exist_ok=True)` | `p.mkdir(parents=True, exist_ok=True)` |
| 取文件名 / 扩展名 | `os.path.basename` / `splitext` | `p.name` / `p.stem` / `p.suffix` |
| 读写小文本文件 | `with open(p, encoding="utf-8") as f:` | `p.read_text(encoding="utf-8")` / `p.write_text(...)` |

> 提示：大文件依然用 `with p.open("r", encoding="utf-8") as f:` 逐行读取，避免 `read_text()` 一次性把几 GB 塞进内存。

## 2. `re`：正则表达式高频实用指南

遇到“从杂乱文本里提取所有邮箱、解析日志行、手机号中间四位脱敏”时，用普通 `split()` 和 `replace()` 会写得很痛苦，这时就该请出 **`re` 正则表达式**。

### 高频元字符速查

| 写法 | 含义 | 例子 |
| --- | --- | --- |
| `\d` / `\w` / `\s` | 数字 / 字母数字下划线 / 空白字符 | `\d{4}` 匹配 4 位数字 |
| `.` | 任意字符（默认不含换行） | `a.c` 匹配 `abc` |
| `+` / `*` / `?` | 1 次或多次 / 0 次或多次 / 0 或 1 次 | `\d+` 匹配整数 |
| `{m,n}` | 重复 m 到 n 次 | `1[3-9]\d{9}` 匹配 11 位手机号 |
| `(...)` | 捕获分组，提取感兴趣的部分 | `(\d{4})-(\d{2})-(\d{2})` |
| `^` / `$` | 字符串开头 / 结尾 | `^ERROR` 匹配错误日志开头 |
| `.*?` | 非贪婪匹配（尽量少吃字符） | `\[(.*?)\]` 匹配单个方括号内容 |

### 四个最常用函数 + `re.compile`

- **`re.search()`**：扫描整个字符串，返回**第一个**匹配对象（没找到返回 `None`）；
- **`re.match()`**：只从字符串**开头**匹配（容易误用，多数场景优先用 `re.search`）；
- **`re.findall()`**：返回**所有**匹配结果的列表；
- **`re.sub()`**：正则替换（支持 `\1` 引用分组）；
- **`re.compile()`**：同一正则反复执行上万次时预编译，代码更清晰且略快。

```python live_py title=re常用函数与分组提取
import re

# 1. search + 命名分组解析日志行
log = "[2026-12-18] ERROR user=小明 code=502"
pattern = re.compile(r"\[(?P<date>\d{4}-\d{2}-\d{2})\] (?P<level>\w+) user=(?P<user>\w+) code=(?P<code>\d+)")
m = pattern.search(log)
if m:
    print("解析结果:", m.groupdict())

# 2. findall 提取所有数字
prices = re.findall(r"\d+(?:\.\d+)?", "苹果 5.5 元，香蕉 3 元，西瓜 12.8 元")
print("提取价格:", prices)

# 3. sub 手机号脱敏（保留前 3 位和后 4 位）
text = "联系手机：13812345678，备用：13987654321"
masked = re.sub(r"(1[3-9]\d)\d{4}(\d{4})", r"\1****\2", text)
print("脱敏后:", masked)
```

预期输出：

```text
解析结果: {'date': '2026-12-18', 'level': 'ERROR', 'user': '小明', 'code': '502'}
提取价格: ['5.5', '3', '12.8']
脱敏后: 联系手机：138****5678，备用：139****4321
```

> **注意**：写正则一律使用**原始字符串 `r"..."`**！否则 `"\d"`、 `"\1"` 会先被 Python 字符串转义吃掉。

## 常见坑速查

| 现象 / 报错 | 原因 | 解法 |
| --- | --- | --- |
| `re.sub` 把分组 `\1` 变成了奇怪字符 | 忘记给替换串加 `r` 前缀 | 写成 `r"\1****\2"` |
| `\[(.*)\]` 把两个括号之间的所有内容一口吞掉 | `*` / `+` 默认**贪婪**匹配 | 改为非贪婪 `\[(.*?)\]` |
| `re.match(r"\d+", "订单123")` 返回 `None` | `match` 只从下标 0 开始 | 改用 `re.search(r"\d+", ...)` |
| `AttributeError: 'NoneType' object has no attribute 'group'` | 没匹配到时直接调了 `m.group()` | 先判断 `if m:` 再取值 |
| `Path.read_text()` 中文乱码 | Windows 默认编码可能为 GBK | 明确传 `encoding="utf-8"` |

## 本节小结

- 路径操作优先用 `pathlib.Path`：`/` 拼接、`.name`/`.stem`/`.suffix` 拆解、`read_text`/`write_text` 读写小文件；
- 写正则表达式一律加 `r"..."` 原始字符串前缀；
- 查一个用 `search`，查全部用 `findall`，替换用 `sub`，注意贪婪 `.*` 与非贪婪 `.*?` 的区别。
