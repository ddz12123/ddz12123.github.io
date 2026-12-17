# 1.1 什么是数据库、SQL 和 ORM

先把三个经常同时出现的词拆清楚，再看看 SQLAlchemy 在整个技术栈里的位置。

## 1. 把数据库想成 Excel 文件

如果没接触过数据库，可以先用电子表格类比：

| 数据库概念 | Excel 类比 | 示例 |
| --- | --- | --- |
| 数据库（Database） | 一本工作簿 | SQLite 是一个 `.db` 文件；MySQL / PostgreSQL 是独立服务 |
| 表（Table） | 一个工作表 | `users`、`orders`、`todos` |
| 列（Column） | 表头字段 | `id`、`name`、`age` |
| 行（Row） | 一条具体记录 | `1, "张三", 20` |

## 2. SQL 与 ORM 各自解决什么问题？

- **SQL**：操作关系型数据库的标准语言，例如 `SELECT name FROM users WHERE age >= 20`。
- **ORM（对象关系映射）**：让你用 **Python 类和对象** 描述表和记录，由框架自动生成参数化 SQL 并把结果转回 Python 对象。

| 操作 | 手写 SQL | SQLAlchemy 2.0（Python） |
| --- | --- | --- |
| 定义表结构 | `CREATE TABLE users (...)` | `class User(Base): ...` |
| 描述一列 | `name VARCHAR(30) NOT NULL` | `name: Mapped[str] = mapped_column(String(30))` |
| 构造一行 | `('张三', 20)` | `User(name="张三", age=20)` |
| 查询记录 | `SELECT * FROM users` | `select(User)` |

## 3. SQLAlchemy 的两层架构：ORM 与 Core

很多人学到一半会困惑：“为什么有时用 `session.add(user)`，有时又看到 `insert(User)`、`update(User)`、`text(...)`？” 因为 SQLAlchemy 分成两层：

```mermaid
flowchart TB
    App["你的业务代码"] --> ORM["ORM 层（面向对象）<br/>Base 模型 / Session / relationship"]
    App --> Core["Core 层（SQL 表达式）<br/>select() / insert() / update() / text()"]
    ORM --> Core
    Core --> Engine["Engine 与连接池"]
    Engine --> Driver["DBAPI 驱动<br/>sqlite3 / pymysql / psycopg"]
    Driver --> DB["SQLite / MySQL / PostgreSQL"]
```

- **ORM 层**：适合日常业务增删改查和表关系（追踪属性修改、自动级联、映射对象）。
- **Core 层**：适合高性能批量写入/更新、复杂聚合查询、或必须写原生 SQL 的场景。
- **2.0 最大的变化**：把 Core 的 `select()` 统一成了 ORM 也能直接使用的查询语法，不用再背两套 API。

## 4. 为什么选 SQLAlchemy 2.0？

- Python 生态事实标准的关系型数据库工具包，换数据库大多只需要改连接 URL。
- 自动参数化查询（占位符绑定），天然防 SQL 注入。
- 原生结合 Python 类型注解（`Mapped[int]`、`Mapped[str | None]`），IDE 补全和 `mypy` / `pyright` 检查都非常友好。

## 本节小结

- 表存数据结构，SQL 是数据库语言，ORM 把表行映射成 Python 类和对象。
- SQLAlchemy 包含 **ORM** 和 **Core** 两层，2.0 用 `select()` 把查询接口统一起来。
- 接下来先搭好环境，再写第一个完整可运行的内存 SQLite 程序。
