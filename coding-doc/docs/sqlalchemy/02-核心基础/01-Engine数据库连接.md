# 2.1 Engine 与数据库连接池

`Engine` 封装了数据库方言（Dialect）、DBAPI 驱动和连接池（Pool），是应用与数据库通信的唯一底层入口。

## 1. 连接 URL 规范与转义

格式：`dialect[+driver]://username:password@host:port/database[?key=value&...]`

| 数据库 | URL 示例 | 关键查询参数 |
| --- | --- | --- |
| SQLite 内存 | `sqlite:///:memory:` | 无 |
| SQLite 相对文件 | `sqlite:///./app.db` | 三个斜杠 `/` |
| SQLite Linux 绝对路径 | `sqlite:////var/data/app.db` | 四个斜杠 `/` |
| MySQL | `mysql+pymysql://root:123456@127.0.0.1:3306/mydb?charset=utf8mb4` | `charset=utf8mb4`（完整 UTF-8 与 emoji） |
| PostgreSQL | `postgresql+psycopg://postgres:123456@127.0.0.1:5432/mydb` | `sslmode=require`（公网/云库） |

密码含保留字符（`@`、`:`、`/`、`?`、`#`、`%`）时，直接拼接会破坏 URL 解析，必须先用 `urllib.parse.quote_plus()` 编码：

```python
from urllib.parse import quote_plus

from sqlalchemy.engine import URL

# 方式 1：quote_plus 转义
safe_pwd = quote_plus("p@ss:123/abc")
url_str = f"mysql+pymysql://root:{safe_pwd}@127.0.0.1:3306/mydb?charset=utf8mb4"

# 方式 2（推荐）：使用 URL.create()，自动处理特殊字符转义
url_obj = URL.create(
    drivername="mysql+pymysql",
    username="root",
    password="p@ss:123/abc",
    host="127.0.0.1",
    port=3306,
    database="mydb",
    query={"charset": "utf8mb4"},
)
```

`URL.create()` 可直接传给 `create_engine(url_obj)`，无需手工转义。

## 2. 惰性创建与连接池实现

`create_engine()` 不会立即建立 TCP 连接，而是在首次调用 `connect()` 或执行 SQL 时才向 DBAPI 发起连接。整个进程应只创建一个全局 `engine` 实例以共享连接池。

```mermaid
flowchart LR
    Call["Session / engine.connect()"] --> Pool["连接池 QueuePool<br/>pool_size 常驻 + max_overflow 突发"]
    Pool --> Ping{"pool_pre_ping?"}
    Ping -->|"SELECT 1 探活成功"| Exec["执行 SQL"]
    Ping -->|"探活失败（服务端断线）"| Rebuild["关闭坏连接并重建"] --> Exec
    Exec -->|"close() / exit with"| Return["ROLLBACK 未提交事务并归还连接"]
    Return --> Pool
```

### 常见连接池类型与适用场景

| 连接池类 | 默认场景 | 行为特征 |
| --- | --- | --- |
| `QueuePool` | MySQL / PostgreSQL / SQLite 文件（默认） | 维护最多 `pool_size` 个常驻连接 + `max_overflow` 个临时溢出连接 |
| `StaticPool` | `sqlite:///:memory:`（默认） | 始终复用同一个内存连接，防止多连接看到不同空内存库 |
| `NullPool` | 按需显式指定（如 Celery / `pytest-asyncio`） | 每次 checkout 新建连接，close 时直接关闭，不复用 |

### 生产常用参数详解

```python
from sqlalchemy import create_engine

engine = create_engine(
    "mysql+pymysql://user:pwd@127.0.0.1:3306/mydb?charset=utf8mb4",
    echo=False,             # True 打印全部 SQL 与绑定参数；生产设为 False
    hide_parameters=True,   # 生产异常日志中隐藏参数值，防止明文密码/手机号泄露
    pool_size=5,            # 连接池常驻空闲连接上限
    max_overflow=10,        # 突发并发额外可创建连接数；峰值总上限 = 5 + 10 = 15
    pool_timeout=30,        # 池满时等待空闲连接的超时秒数，超时抛 TimeoutError
    pool_recycle=1800,      # 连接存活超过 1800s 后在下次借出时主动重建（应小于 MySQL wait_timeout）
    pool_pre_ping=True,     # 借出连接前执行轻量探活（如 SELECT 1），自动丢弃已断开连接
    pool_reset_on_return="rollback",  # 默认行为：归还连接前自动回滚残留未提交事务
)
```

- **SQLite 注意事项**：文件型 SQLite 默认使用 `check_same_thread=True`，在多线程 Web 服务（如 FastAPI 普通 `def` 路由线程池）中使用时需传 `connect_args={"check_same_thread": False}`；高并发写入还常配合 `PRAGMA journal_mode=WAL` 与 `PRAGMA busy_timeout=5000`。
- **连接池尺寸与并发的关系**：单进程内总连接数上限 = `pool_size + max_overflow`；多进程部署（如 Gunicorn 4 workers）时，数据库承受的峰值连接数 = `worker 数 × (pool_size + max_overflow)`，不得超过数据库 `max_connections`。

## 3. `engine.connect()` vs `engine.begin()` 与 `text()` 参数化

SQLAlchemy 2.0 移除了 Core 层的隐式 autocommit。两者区别在于事务边界管理：

| 方法 | 事务提交规则 | 适用场景 |
| --- | --- | --- |
| `with engine.connect() as conn:` | **显式提交**（必须调 `conn.commit()`），否则退出 `with` 时自动回滚 | 只读查询、需要手工控制多段提交/回滚 |
| `with engine.begin() as conn:` | **自动管理**：正常退出 `with` 自动 `COMMIT`，抛异常自动 `ROLLBACK` | 写操作或 DDL |

```python
from sqlalchemy import create_engine, text

engine = create_engine("sqlite:///:memory:")

with engine.begin() as conn:
    conn.execute(text("CREATE TABLE notes (id INTEGER PRIMARY KEY, title TEXT)"))
    # 传入字典列表时自动以 executemany 批量执行
    conn.execute(
        text("INSERT INTO notes (title) VALUES (:t)"),
        [{"t": "学习 Engine"}, {"t": "参数化查询"}],
    )

with engine.connect() as conn:
    rows = conn.execute(
        text("SELECT id, title FROM notes WHERE id = :id"),
        {"id": 2},
    ).all()
    print("结果:", rows)
```

输出：

```text
结果: [(2, '参数化查询')]
```

### 参数绑定底层格式与防注入

`text("... WHERE title = :t")` 中的命名占位符 `:t` 由各驱动 Dialect 在执行前改写为底层 DBAPI 占位符：

- SQLite (`pysqlite`) → `?`
- MySQL (`pymysql`) → `%s`
- PostgreSQL (`asyncpg` / `psycopg`) → `$1` / `%s`

参数值通过 DBAPI 的绑定参数通道独立传输，不参与 SQL 语法解析，因此 `' OR '1'='1` 只会被视为字面字符串。**严禁**使用 f-string 或 `%` 格式化拼接 SQL 值；表名、列名、排序方向等**标识符**无法用 `:param` 绑定，必须走代码级白名单映射。

## 4. `engine.dispose()` 与启动探活

- 需要服务启动时立即验证数据库连通性（fail-fast）：
  ```python
  with engine.connect() as conn:
      conn.execute(text("SELECT 1"))
  ```
- 服务关闭或 `fork()` 多进程前，调用 **`engine.dispose()`** 关闭池内全部空闲连接（防止子进程继承父进程 TCP socket 导致协议错乱）。

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `OperationalError: (2006, 'MySQL server has gone away')` | 服务端因 `wait_timeout` 断开了空闲连接 | 开启 `pool_pre_ping=True`，并使 `pool_recycle` 小于服务端 `wait_timeout` |
| `TimeoutError: QueuePool limit of size X overflow Y reached` | 未关闭 Session/Connection 导致连接泄漏，或池容量不足 | 确认使用 `with` / `try-finally` 关闭；排查事务内慢 I/O；合理扩容 |
| `OperationalError: unable to open database file` | SQLite 路径斜杠数错误或父目录不存在 | 相对路径 `///`，Linux 绝对路径 `////`，确保目录存在 |
| `ProgrammingError` 或 `ArgumentError` 于密码含 `@` | URL 未转义 | 改用 `URL.create(...)` 或 `quote_plus(password)` |
| `engine.connect()` 写操作后库内无数据 | 2.0 不自动提交 | 显式调用 `conn.commit()` 或改用 `engine.begin()` |

## 本节小结

- 含特殊字符的连接串推荐 `URL.create()`；`create_engine()` 惰性初始化，进程内保持单例。
- 生产 MySQL/PG 必配 `pool_pre_ping=True` 与 `pool_recycle`，并按 `worker 数 × (pool_size + max_overflow)` 控制总连接数。
- 原生 SQL 用 `text()` + `:param` 占位符；标识符（表名/列名/排序）仅允许白名单映射。
