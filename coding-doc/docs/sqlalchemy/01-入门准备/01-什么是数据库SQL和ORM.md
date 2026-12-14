# 1.1 什么是数据库、SQL 和 ORM

数据库是持久保存数据并支持高效查询、并发访问的软件；SQL 是操作关系型数据库的语言；ORM 把表映射为 Python 类，让读写数据变成操作对象。SQLAlchemy 是 Python 的 ORM 工具包，分 Core 与 ORM 两层。

## 数据库与关系型数据库

数据只放在程序内存里，进程退出即丢失：

```python
record = {"date": "2026-07-26", "item": "午饭", "amount": 25.5}
```

数据库负责把数据持久化到硬盘，并提供查询、并发访问与断电安全。关系型数据库用行和列组成的表存数据，常见的有：

| 数据库 | 特点 | 适用场景 |
|--------|------|---------|
| **SQLite** | 单文件、零配置、Python 自带 | 学习、小工具、手机 App |
| **MySQL** | 最流行的开源数据库 | 各类网站、中小企业 |
| **PostgreSQL** | 功能最强的开源数据库 | 复杂业务、大型项目 |
| SQL Server / Oracle | 商业数据库 | 传统企业 |

本教程使用 **SQLite**。ORM 代码从 SQLite 换到 MySQL/PostgreSQL 时主要改连接字符串（见 2.1）。

**users 表（用户表）**

| id | name | email | age |
|----|------|-------|-----|
| 1  | 张三 | zhangsan@qq.com | 25 |
| 2  | 李四 | lisi@qq.com | 30 |

术语：

- **表（Table）**：一类数据的集合，如用户表、订单表；
- **行（Row）/ 记录（Record）**：表中的一条数据；
- **列（Column）/ 字段（Field）**：数据的一个属性，如 `name`；
- **主键（Primary Key）**：唯一标识一行的字段，通常是自增的 `id`；
- **外键（Foreign Key）**：指向另一张表主键的字段，用来表达关系（第 4 章详讲）。

## SQL 与 CRUD

SQL（Structured Query Language）是关系型数据库的查询语言：

```sql
-- 查询所有年龄大于 20 的用户
SELECT * FROM users WHERE age > 20;

-- 插入一条新用户
INSERT INTO users (name, email, age) VALUES ('王五', 'wangwu@qq.com', 28);

-- 更新用户信息
UPDATE users SET age = 26 WHERE name = '张三';

-- 删除用户
DELETE FROM users WHERE id = 2;
```

这四种操作合称 **CRUD**：

- **C**reate（增）→ `INSERT`
- **R**ead（查）→ `SELECT`
- **U**pdate（改）→ `UPDATE`
- **D**elete（删）→ `DELETE`

入门只需认识这四条语句；后文关键示例会标注 SQLAlchemy 生成的 SQL。

## 直接写 SQL 的问题

用 Python 自带的 `sqlite3` 模块直接写 SQL（假定 `app.db` 中已有 `users` 表）：

```python
import sqlite3

conn = sqlite3.connect("app.db")
cursor = conn.cursor()
cursor.execute("SELECT * FROM users WHERE age > ?", (20,))
rows = cursor.fetchall()
# rows 是一堆元组: [(1, '张三', 'zhangsan@qq.com', 25), ...]
name = rows[0][1]   # 取名字要记住 name 是第 2 列
```

问题：

1. **SQL 是字符串**，写错只能在运行时发现；
2. **结果是元组**，`rows[0][1]` 这类下标访问难读易错；
3. **换数据库要改 SQL**，各方言有差异；
4. **手动拼 SQL** 容易引入 SQL 注入。

## ORM：表映射成类

**ORM（Object Relational Mapping，对象关系映射）** 把表映射成类、行映射成对象、字段映射成属性：

| 数据库世界 | Python 世界 |
|-----------|------------|
| 表 users | 类 `User` |
| 一行记录 | 一个 `User` 对象 |
| 字段 name | 属性 `user.name` |
| SQL 语句 | 方法调用 / 表达式 |

同样一个查询，用 SQLAlchemy（假定已定义 `User` 模型、拿到 `session`，见 2.2、2.3）：

```python
stmt = select(User).where(User.age > 20)
users = session.scalars(stmt).all()
# users 是一堆 User 对象
name = users[0].name   # 属性访问
```

SQLAlchemy 自动生成并执行 SQL，把结果以 `User` 对象返回。

## SQLAlchemy 的 Core 与 ORM 两层

SQLAlchemy 是 Python 的数据库工具包和 ORM（2006 年发布），分两层：

```mermaid
flowchart TD
    orm["SQLAlchemy ORM<br/>面向对象层：User 类、Session、relationship"]
    core["SQLAlchemy Core（ORM 构建在它之上）<br/>底层：Engine、连接池、SQL 表达式、方言"]
    driver["数据库驱动（sqlite3 / pymysql）"]
    db[("数据库（SQLite / MySQL / PG）")]
    orm --> core
    core -->|生成 SQL| driver
    driver --> db
```

- **Core**：连接数据库、管理连接池、构建 SQL，如 `create_engine`、`text()`；
- **ORM**：建立在 Core 之上，提供类映射、Session 与关系管理。

本教程使用 SQLAlchemy 2.0（2023 年发布）语法。`session.query(User).filter(...)` 是 1.x 旧写法，2.0 项目改用 `select()`。

## 一条 Web 请求的链路

FastAPI 负责路由与序列化，SQLAlchemy 负责读写数据库：

```mermaid
flowchart LR
    client["浏览器 / App"] -->|HTTP 请求| route["FastAPI（路由）"]
    route --> orm["SQLAlchemy（ORM）"]
    orm --> db[(数据库)]
    db -->|User 对象| ser["FastAPI（序列化）"]
    ser -->|JSON 响应| client
```

完整实现见第 6 章。

## 小结

- 数据库解决持久化、查询、并发问题；关系型数据库用行 × 列的表存数据。
- SQL 的四种基本操作是 CRUD（增删改查）。
- ORM 把表/行/字段映射为类/对象/属性，避免手写 SQL 与下标取列。
- SQLAlchemy 分 Core（Engine、连接池、SQL 表达式）和 ORM（类映射、Session、关系）两层。
- 2.0 用 `select()` 查询，`session.query()` 属于 1.x 旧写法。
- FastAPI 提供路由与序列化，与 SQLAlchemy 组成 Web 后端链路。