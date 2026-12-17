# 2.1 Engine 数据库连接

`Engine` 是整个 SQLAlchemy 应用连向数据库的“总开关”：它根据连接 URL 选择对应方言与驱动，并内部维护一个连接池。

## 1. 常见数据库连接 URL

标准格式：`数据库类型+驱动://用户名:密码@主机:端口/数据库名`

| 数据库 | URL 示例 |
| --- | --- |
| SQLite（内存） | `sqlite:///:memory:` |
| SQLite（相对路径文件） | `sqlite:///./app.db` |
| SQLite（Linux 绝对路径） | `sqlite:////var/data/app.db` |
| MySQL | `mysql+pymysql://root:123456@127.0.0.1:3306/mydb?charset=utf8mb4` |
| PostgreSQL | `postgresql+psycopg://postgres:123456@127.0.0.1:5432/mydb` |

:::tip 密码安全
真实项目里不要把账号密码硬编码进源码，改从环境变量读取（如 `os.environ["DATABASE_URL"]`）。如果密码里包含 `@`、`:`、`/`、`#` 等特殊字符，先用 `urllib.parse.quote_plus(password)` 编码，否则 URL 会解析错误。
:::

## 2. 惰性连接与连接池工作原理

`create_engine(...)` 本身是**惰性**的：调用它时不会立刻建 TCP 连接，只有真正执行 SQL 时才会向连接池借用连接；一个进程通常只需创建一个全局 `engine`。

```mermaid
flowchart LR
    Req["Session / engine.connect()"] -->|"借用连接"| Pool["Engine 连接池<br/>pool_size + max_overflow"]
    Pool -->|"空闲连接可用"| Ping{"pool_pre_ping?"}
    Ping -->|"探活通过"| DB["执行 SQL"]
    Ping -->|"连接已断"| Reconn["丢弃并重连"] --> DB
    DB -->|"exit with 块"| Pool
```

MySQL / PostgreSQL 生产常用配置：

```python
engine = create_engine(
    "mysql+pymysql://user:pwd@127.0.0.1:3306/mydb?charset=utf8mb4",
    echo=False,          # 开发调试改 True，控制台会打印每条 SQL 和参数
    pool_size=5,         # 常驻连接数
    max_overflow=10,     # 高峰期最多额外创建的连接数（总上限 15）
    pool_timeout=30,     # 连接池满时最多等待秒数
    pool_recycle=1800,   # 定期回收连接，避免 MySQL wait_timeout 断线
    pool_pre_ping=True,  # 每次借出前发轻量探活，防“连接已断开”报错
)
```

> 说明：SQLite 使用本地文件锁，不需要（也通常不配合）`pool_size` / `max_overflow` 调优；Web 服务多线程使用 SQLite 文件时，需在 `connect_args={"check_same_thread": False}` 中放开线程校验。

## 3. 用 `engine.connect()` 执行参数化原生 SQL

偶尔需要执行 DDL、健康检查 `SELECT 1` 或复杂报表 SQL 时，直接用 `engine.connect()` + `text()`。**必须用 `:参数名` 绑定参数，严禁用 f-string 拼 SQL**：

```python
from sqlalchemy import create_engine, text

engine = create_engine("sqlite:///:memory:", echo=False)

with engine.connect() as conn:
    conn.execute(text("CREATE TABLE notes (id INTEGER PRIMARY KEY, title TEXT)"))
    conn.execute(
        text("INSERT INTO notes (title) VALUES (:t)"),
        [{"t": "学习 Engine"}, {"t": "防 SQL 注入"}],
    )
    conn.commit()

    rows = conn.execute(
        text("SELECT id, title FROM notes WHERE id = :id"),
        {"id": 2},
    ).all()
    print("参数化查询:", rows)
```

输出：

```text
参数化查询: [(2, '防 SQL 注入')]
```

> 如果想少写一次 `conn.commit()`，也可以用 `with engine.begin() as conn:`：块内正常结束自动提交，抛异常自动回滚。

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `text(f"... WHERE name = '{name}'")` | 用 f-string 拼接用户输入，存在 SQL 注入漏洞 | 改成 `text("... WHERE name = :name")` 并传 `{"name": name}` |
| SQLite 打开文件报 `unable to open database file` | 相对/绝对路径斜杠数写错，或父目录不存在 | 相对路径 3 个斜杠 `sqlite:///./app.db`，Linux 绝对路径 4 个斜杠 `sqlite:////data/app.db` |
| 服务空闲几小时后报 `MySQL server has gone away` | 服务端超时关闭了空闲连接 | 打开 `pool_pre_ping=True` 并配置 `pool_recycle=1800` |
| 用 `engine.connect()` 插入后没落盘 | 2.0 默认不在执行后自动提交 | 调用 `conn.commit()`，或改用 `with engine.begin() as conn:` |

## 本节小结

- 一个应用通常只创建一个全局 `engine`；`create_engine` 是惰性的。
- 生产环境连 MySQL/PG 记得配 `pool_pre_ping=True`、`pool_recycle` 和合理的连接池上限。
- 执行原生 SQL 统一用 `text()` + `:param` 参数绑定，写操作记得提交。

## 练习

1. 用 `with engine.begin() as conn:` 向内存表插入 2 条商品记录，再按 `id` 查出其中 1 条。

<details>
<summary>参考答案</summary>

```python
from sqlalchemy import create_engine, text

engine = create_engine("sqlite:///:memory:")
with engine.begin() as conn:
    conn.execute(text("CREATE TABLE items (id INTEGER PRIMARY KEY, name TEXT)"))
    conn.execute(text("INSERT INTO items (name) VALUES (:n)"), [{"n": "笔"}, {"n": "本子"}])

with engine.connect() as conn:
    print(conn.execute(text("SELECT name FROM items WHERE id = :i"), {"i": 1}).all())
```

输出：

```text
[('笔',)]
```

</details>
