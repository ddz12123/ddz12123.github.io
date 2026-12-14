# 2.1 Engine：数据库连接的起点

Engine 是 SQLAlchemy 到数据库的连接入口，负责解析连接字符串、建立连接并管理连接池。

## 创建 Engine

```python
from sqlalchemy import create_engine

engine = create_engine("sqlite:///app.db", echo=True)
```

`create_engine()` 接收一个**连接字符串（URL）**，返回 `Engine` 对象。

创建 Engine 时并不会真的连接数据库（惰性连接），第一次执行 SQL 时才建立连接。

## 连接字符串格式

```text
方言+驱动://用户名:密码@主机:端口/数据库名
dialect+driver://username:password@host:port/database
```

各数据库的写法：

```python
# ---------- SQLite（文件型，无需账号密码） ----------
# 相对路径：当前目录下的 app.db（注意是三个斜杠）
create_engine("sqlite:///app.db")

# 绝对路径（Windows，三个斜杠后接盘符路径）
create_engine("sqlite:///D:/data/app.db")

# 内存数据库：程序退出即消失，适合测试
create_engine("sqlite:///:memory:")

# ---------- MySQL（需要 pip install pymysql） ----------
create_engine("mysql+pymysql://root:mypassword@localhost:3306/mydb?charset=utf8mb4")

# ---------- PostgreSQL（需要 pip install psycopg2-binary） ----------
create_engine("postgresql+psycopg2://postgres:mypassword@localhost:5432/mydb")
```

密码含 `@`、`#`、`/` 等特殊字符时要做 URL 编码：

```python
from urllib.parse import quote_plus

password = quote_plus("p@ss#word")
engine = create_engine(f"mysql+pymysql://root:{password}@localhost/mydb")
```

## create_engine 的常用参数

```python
engine = create_engine(
    "sqlite:///app.db",
    echo=True,           # 打印所有执行的 SQL（生产环境务必关掉）
    pool_size=5,         # 连接池常驻连接数（SQLite 不需要，MySQL/PG 有用）
    max_overflow=10,     # 高峰期最多额外多开的连接数
    pool_recycle=3600,   # 连接使用多久后强制回收（秒），防止 MySQL "8小时断连"问题
    pool_pre_ping=True,  # 每次取连接前先测试是否可用，自动剔除失效连接（推荐开启）
)
```

学习阶段只需 `echo=True`；连接池参数在部署 MySQL/PostgreSQL 时配置。

## 连接池

建立连接要经过 TCP 握手、认证，耗时数十毫秒；每次查询都新建再关闭连接性能较差，因此 Engine 内置**连接池（Connection Pool）**：

```mermaid
flowchart LR
    sa[session A] -->|借| pool
    sb[session B] -->|借| pool
    sc[session C] -->|还| pool
    subgraph pool["Engine 连接池"]
        c1[连接1]
        c2[连接2]
        c3[连接3]
        c4[连接4]
    end
    pool --> db[(数据库)]
```

- 连接用完不销毁，而是**归还池子**，下次直接复用；
- 因此整个应用对一个数据库只创建一个 Engine（模块级全局变量），不要在函数里反复调用 `create_engine`。

## 用 Engine 直接执行 SQL（Core 方式）

ORM 之外偶尔要跑原生 SQL（复杂报表、性能调优），用 `text()` 包裹：

```python
from sqlalchemy import create_engine, text

engine = create_engine("sqlite:///app.db")

with engine.connect() as conn:
    result = conn.execute(text("SELECT id, name FROM users WHERE age > :min_age"),
                          {"min_age": 18})
    for row in result:
        print(row.id, row.name)   # 可以按属性名访问
```

（假定 `app.db` 中已有 `users` 表。）

要点：

1. **必须用 `text()` 包裹 SQL 字符串**，直接传字符串会报错；
2. **参数用 `:名字` 占位，值用字典传**，永远不要用 f-string 拼 SQL（SQL 注入风险）。

```python
# ❌ 危险！SQL 注入漏洞
conn.execute(text(f"SELECT * FROM users WHERE name = '{user_input}'"))

# ✅ 安全：参数化查询
conn.execute(text("SELECT * FROM users WHERE name = :name"), {"name": user_input})
```

3. 写操作需要提交：

```python
with engine.begin() as conn:    # engine.begin() 结束时自动 commit
    conn.execute(text("UPDATE users SET age = age + 1"))
```

## connect() 与 begin() 的区别

| 写法 | 行为 |
|------|------|
| `with engine.connect() as conn:` | 结束时**回滚**未提交的更改（需手动 `conn.commit()`） |
| `with engine.begin() as conn:` | 结束时**自动提交**（出异常则回滚） |

只读查询用 `connect()`，写操作可用 `begin()` 自动提交。日常增删改查主要使用 Session（见 2.3）。

## 验证连接

```python
from sqlalchemy import text

try:
    with engine.connect() as conn:
        conn.execute(text("SELECT 1"))
    print("数据库连接正常")
except Exception as e:
    print(f"连接失败: {e}")
```

## 小结

- Engine 是连接工厂 + 连接池管理者，一个数据库只建一个，全局复用。
- 连接字符串格式为 `方言+驱动://用户:密码@主机:端口/库名`，SQLite 是 `sqlite:///文件路径`。
- `create_engine` 惰性连接，首次执行 SQL 才连库；`echo=True` 打印真实执行的 SQL。
- 原生 SQL 必须用 `text()` 包裹，参数化传值，严禁 f-string 拼接。
- `connect()` 结束回滚未提交更改，`begin()` 结束自动提交。