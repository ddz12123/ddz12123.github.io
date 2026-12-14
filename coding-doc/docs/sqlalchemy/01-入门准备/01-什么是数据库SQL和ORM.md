# 1.1 什么是数据库、SQL 和 ORM

> 一句话：一眼看懂数据库、SQL 和 ORM 各自是什么，知道为什么要学 SQLAlchemy。

## 知识点 1：数据库、表、行、列

把数据库想成一本 Excel 表格文件：

- **数据库（Database）**：整本工作簿（如 SQLite 就是一个 `.db` 文件，MySQL/PostgreSQL 是独立服务）。
- **表（Table）**：一个工作表（如 `users` 用户表、`orders` 订单表）。
- **列（Column）**：表头字段（如 `id`、`name`、`age`）。
- **行（Row）**：一条具体记录（如 `1, 张三, 20`）。

## 知识点 2：SQL 与 ORM

- **SQL**：操作关系型数据库的标准语言（如 `SELECT name FROM users WHERE age >= 20`）。
- **ORM（对象关系映射）**：让你用 **Python 类和对象**操作数据库，由框架自动翻译成 SQL。

| 概念 | 数据库 | SQLAlchemy（Python） |
|------|--------|---------------------|
| 表 | `users` | `class User(Base):` |
| 列 | `name VARCHAR(30)` | `name: Mapped[str]` |
| 行 | `('张三', 20)` | `User(name='张三', age=20)` |
| 查询 | `SELECT * FROM users` | `select(User)` |

## 知识点 3：为什么选 SQLAlchemy 2.0

- Python 生态事实标准的 ORM，支持 SQLite、MySQL、PostgreSQL 等几乎所有关系型数据库。
- 自动参数化查询，天然防 SQL 注入；改数据库时大多只需要换连接地址。
- 2.0 版本原生支持 Python 类型注解（`Mapped[...]`），IDE 补全和静态检查都很友好。

## 小结

- 数据库存表，表有列（字段）和行（记录）。
- SQL 是底层查询语言；ORM 把表和行映射成 Python 类和对象。
- 本教程专注纯 **SQLAlchemy 2.0** 写法，不混 Web 框架；如需接 Web API 请配合 [FastAPI 教程](../../fastapi/)。
