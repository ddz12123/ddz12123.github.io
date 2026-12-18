# 12.2 日志模块 logging

> 本节涉及文件日志的示例请复制到本地 `.py` 文件运行；基础控制台示例也可在本地快速验证。

写练习脚本用 `print()` 很方便，但项目一上线，`print()` 的短板立刻暴露：没有时间戳、不知道哪一行哪个模块打的、没法按级别开关调试信息、更没法自动写进日志文件并按大小切分。

Python 标准库自带的 **`logging`** 模块，就是工程项目记录运行状态的标配。

## 5 个日志级别（从低到高）

设置某个级别后，**等于或高于**该级别的日志才会输出，低于的会被自动忽略：

| 级别 | 数值 | 什么时候用 |
| --- | --- | --- |
| `DEBUG` | 10 | 开发排错用的细节信息（如 SQL 参数、变量快照），上线通常关闭 |
| `INFO` | 20 | 正常关键节点（如“服务启动成功”、“任务完成”） |
| `WARNING` | 30 | **默认级别**：有异常征兆但程序还能继续跑（如磁盘偏低、重试） |
| `ERROR` | 40 | 某个功能失败了（如接口超时、写入失败），但进程未崩溃 |
| `CRITICAL` | 50 | 严重故障，程序可能无法继续运行 |

## 快速上手：`logging.basicConfig()`

单文件小脚本只需在程序入口调用一次 `basicConfig`：

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)

logger = logging.getLogger(__name__)
logger.debug("这条 DEBUG 不会显示，因为级别是 INFO")
logger.info("服务已启动，监听端口 %d", 8000)
logger.warning("缓存未命中，降级查询数据库")
```

预期输出（时间戳随运行时间变化）：

```text
2026-12-18 10:00:00 [INFO] __main__: 服务已启动，监听端口 8000
2026-12-18 10:00:00 [WARNING] __main__: 缓存未命中，降级查询数据库
```

注意两个好用又专业的小细节：

1. **用 `%s` / `%d` 占位符而不是 f-string**：`logger.debug("结果: %s", big_obj)` 在 `DEBUG` 关闭时不会浪费 CPU 做字符串拼接；
2. **用 `logging.getLogger(__name__)`**：会自动带上当前模块名（如 `app.services.order`），一眼定位日志出处。

## 工程规范架构：`Logger → Handler → Formatter`

真实项目通常同时把日志**输出到终端 + 写入滚动切分的日志文件**，这时需要理解 `logging` 的三层组件：

```mermaid
flowchart LR
    L["Logger<br/>logging.getLogger(__name__)<br/>按级别过滤并接收日志"] --> H1["StreamHandler<br/>输出到控制台"]
    L --> H2["RotatingFileHandler<br/>写入文件并按大小轮转"]
    H1 --> F1["Formatter<br/>时间 / 级别 / 模块 / 消息"]
    H2 --> F2["Formatter<br/>统一格式"]
```

完整配置示例（本地运行，会在当前目录生成 `app.log`）：

```python
import logging
from logging.handlers import RotatingFileHandler

def setup_logger(name: str = "app") -> logging.Logger:
    logger = logging.getLogger(name)
    logger.setLevel(logging.INFO)

    if logger.handlers:              # 防止重复调用导致同一条日志打印多次
        return logger

    formatter = logging.Formatter(
        "%(asctime)s [%(levelname)s] %(name)s:%(lineno)d - %(message)s"
    )

    console = logging.StreamHandler()
    console.setFormatter(formatter)

    # 单个文件满 5MB 自动轮转，最多保留 3 个历史备份
    file_handler = RotatingFileHandler(
        "app.log", maxBytes=5 * 1024 * 1024, backupCount=3, encoding="utf-8"
    )
    file_handler.setFormatter(formatter)

    logger.addHandler(console)
    logger.addHandler(file_handler)
    return logger

logger = setup_logger()
logger.info("应用初始化完成")

try:
    1 / 0
except ZeroDivisionError:
    logger.exception("计算失败")     # 自动附带完整 Traceback 堆栈！
```

预期控制台输出（同时完整写入 `app.log`）：

```text
2026-12-18 10:00:00,123 [INFO] app:31 - 应用初始化完成
2026-12-18 10:00:00,124 [ERROR] app:36 - 计算失败
Traceback (most recent call last):
  ...
ZeroDivisionError: division by zero
```

> 捕获异常记录日志时，优先用 **`logger.exception("原因")`**（等价于 `logger.error("原因", exc_info=True)`），它会把完整报错堆栈一起记下来，排错不用靠猜。

## 常见坑速查

| 现象 / 问题 | 原因 | 解法 |
| --- | --- | --- |
| `logger.info(...)` 什么也不输出 | 未配置级别时默认是 `WARNING` | 在入口调用 `basicConfig(level=logging.INFO)` 或 `logger.setLevel(...)` |
| 第二次调用 `logging.basicConfig(...)` 没生效 | 根 Logger 已有 Handler 时 `basicConfig` 会被忽略 | 只在程序入口配置一次（或仅在确需覆盖时传 `force=True`） |
| 同一条日志重复打印两遍 | 多次 `addHandler` 或子 Logger 向父 Logger 冒泡传播 | 加 `if logger.handlers:` 判断；必要时设 `logger.propagate = False` |
| 日志文件无限膨胀占满磁盘 | 用了普通 `FileHandler` | 改用 `RotatingFileHandler` 或 `TimedRotatingFileHandler` 自动轮转 |
| 中文日志乱码 | Windows 下文件处理器默认编码不是 UTF-8 | 传 `encoding="utf-8"` |

## 本节小结

- 日志分 5 级：`DEBUG < INFO < WARNING < ERROR < CRITICAL`，默认只显示 `WARNING` 及以上；
- 模块内统一写 `logger = logging.getLogger(__name__)`，传参优先用 `%s` 延迟格式化；
- 工程项目用 `StreamHandler` + `RotatingFileHandler` + `Formatter` 同时兼顾终端查看与文件轮转；
- `except` 块里用 `logger.exception(...)` 自动保留完整异常堆栈。
