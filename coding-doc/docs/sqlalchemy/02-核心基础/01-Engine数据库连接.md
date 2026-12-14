# 2.1 Engine 数据库连接

> 一句话：学会用 `create_engine` 连接各种数据库、开启 SQL 日志调试、理解连接池并安全地执行原生 SQL。

## 知识点 1：常见数据库连接 URL

格式：`数据库类型+驱动://用户名:密码@主机:端口/数据库名`

| 数据库 | URL 示例 |
|--------|---------|
| SQLite（内存） | `sqlite:///:memory:` |
| SQLite（文件） | `sqlite:///./app.db` |
| MySQL | `mysql+pymysql://root:123456@127.0.0.1:3306/mydb?charset=utf8mb4` |
| PostgreSQL | `postgresql+psycopg://postgres:123456@127.0.0.1:5432/mydb` |

:::tip
`create_engine(...)` 是**惰性**的：调用它时不会立刻连数据库，真正执行 SQL 时才会建立连接。一个进程通常只需创建一个全局 `engine`。
:::

## 知识点 2：调试日志与连接池参数

```python
engine = create_engine(
    "mysql+pymysql://user:pwd@127.0.0.1:3306/mydb",
    echo=True,          # 开发时打印每条 SQL，生产改回 False
    pool_size=5,        # 连接池常驻连接数
    max_overflow=10,    # 高峰期最多额外创建的连接数
    pool_pre_ping=True, # 每次取连接前探活，防止 MySQL 超时断线
)
```

## 知识点 3：用 `engine.connect()` 执行参数化原生 SQL

原生 SQL 必须用 `text()` 包裹，并用 `:参数名` 绑定参数，**严禁自己用 f-string 拼 SQL**（防 SQL 注入）。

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

运行结果：

```text
参数化查询: [(2, '防 SQL 注入')]
```

## 常见错误

### 1. 用 f-string 拼接 SQL

❌ `text(f"SELECT * FROM users WHERE name = '{name}'")` —— 存在 SQL 注入漏洞。

✅ 用占位符：`text("SELECT * FROM users WHERE name = :name")` 并传入 `{"name": name}`。

### 2. SQLite 文件路径斜杠数量写错

相对路径是**三个斜杠** `sqlite:///./app.db`；Linux 绝对路径是**四个斜杠** `sqlite:////var/data/app.db`。

## 小结

- `engine` 一个程序只创建一次，通过 URL 切换 SQLite / MySQL / PostgreSQL。
- 开发开启 `echo=True` 看 SQL，生产开启 `pool_pre_ping=True` 防断连。
- 执行原生 SQL 必须用 `text()` + `:param` 参数绑定，执行写操作记得 `conn.commit()`。

## 练习

1. 用 `text()` 向内存表插入 2 条记录并按条件查出其中 1 条。

<details>
<summary>参考答案</summary>

```python
from sqlalchemy import create_engine, text

engine = create_engine("sqlite:///:memory:")
with engine.connect() as conn:
    conn.execute(text("CREATE TABLE items (id INTEGER PRIMARY KEY, name TEXT)"))
    conn.execute(text("INSERT INTO items (name) VALUES (:n)"), [{"n": "笔"}, {"n": "本子"}])
    conn.commit()
    print(conn.execute(text("SELECT name FROM items WHERE id = :i"), {"i": 1}).all())
```

输出：

```text
[('笔',)]
```

</details>
