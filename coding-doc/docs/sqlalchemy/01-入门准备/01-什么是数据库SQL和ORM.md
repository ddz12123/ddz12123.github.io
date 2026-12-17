# 1.1 关系型数据库、SQL 与 SQLAlchemy 架构

本节说明关系型数据库的核心概念、ORM 的映射机制与边界，以及 SQLAlchemy 2.0 的双层架构。

## 1. 关系型数据库基本模型

关系型数据库以**二维表（Table）**组织数据，相比普通内存数据结构或本地 JSON 文件，它提供四项核心保证：

1. **强模式约束（Schema）**：每列必须声明数据类型与约束（`NOT NULL`、`UNIQUE`、`PRIMARY KEY`、`FOREIGN KEY`），非法数据在写入阶段直接被数据库拒绝。
2. **索引检索**：通过 B+ 树等索引结构将等值/范围查询从全表扫描降为对数级查找。
3. **ACID 事务**：原子性、一致性、隔离性、持久性，确保多步写操作不会因异常或崩溃留下中间态。
4. **并发控制**：通过锁机制与 MVCC 处理多连接同时读写，避免丢失更新。

核心术语对照：

| 术语 | 定义 | 示例 |
| --- | --- | --- |
| **Database（数据库）** | 表的逻辑集合（SQLite 对应单个 `.db` 文件，MySQL/PG 为独立服务进程） | `app_db` |
| **Table（表）** | 具有固定列定义的记录集合 | `users`、`orders` |
| **Column（列 / 字段）** | 具有名称、类型和约束的属性定义 | `id BIGINT PK`、`name VARCHAR(30) NOT NULL` |
| **Row（行 / 记录）** | 符合表定义的一条具体元组 | `(1, 'alice', 20)` |
| **Primary Key（主键）** | 唯一标识一行记录的列或列组合，非空且唯一 | `id` |
| **Foreign Key（外键）** | 引用另一张表主键（或唯一键）的列，用于维护引用完整性 | `orders.user_id -> users.id` |

## 2. SQL 与 ORM 的对应关系与边界

数据库只解析 **SQL**。直接用 DBAPI（如 `sqlite3`、`pymysql`）拼接 SQL 存在结果索引难读、跨方言差异以及字符串拼接导致的 SQL 注入风险。**ORM（Object-Relational Mapping）** 将数据库结构映射为 Python 类与对象，并自动使用参数化占位符执行 SQL。

| SQL / 数据库层 | SQLAlchemy 2.0 ORM 层 |
| --- | --- |
| `CREATE TABLE users (...)` | `class User(Base): __tablename__ = "users"` |
| `name VARCHAR(30) NOT NULL` | `name: Mapped[str] = mapped_column(String(30))` |
| `INSERT INTO users (name, age) VALUES (?, ?)` | `session.add(User(name="alice", age=20))` |
| `SELECT * FROM users WHERE age >= ?` | `session.scalars(select(User).where(User.age >= 20))` |

ORM 的边界：
- **优势**：类型安全、防 SQL 注入、对象脏检查、自动维护关联与级联、平滑切换数据库方言。
- **不擅长的场景**：复杂窗口函数、数据库特有语法（如 PG 全文检索、MySQL 特殊 Hint）、超大规模 ETL。此时应退回 SQLAlchemy Core 或 `text()` 原生参数化 SQL，而不是硬凑嵌套 ORM。

## 3. SQLAlchemy 2.0 双层架构：ORM 与 Core

SQLAlchemy 由两层组成，两者共用同一个 `Engine` 与底层 DBAPI 驱动：

```mermaid
flowchart TB
    App["业务代码"] --> ORM["ORM 层<br/>DeclarativeBase / Mapped / Session / relationship"]
    App --> Core["Core 层<br/>Table / select() / insert() / update() / delete() / text()"]
    ORM --> Core
    Core --> Engine["Engine + Pool + Dialect<br/>方言 SQL 生成与连接池管理"]
    Engine --> Driver["DBAPI 2.0 驱动<br/>sqlite3 / pymysql / psycopg"]
    Driver --> DB["SQLite / MySQL / PostgreSQL"]
```

两层分工：

| 维度 | ORM 层 | Core 层 |
| --- | --- | --- |
| 抽象对象 | 映射类（`User`）、实例（`user`）、`Session` | `Table` / `Column`、SQL 表达式、`Connection` |
| 核心机制 | 工作单元（Unit of Work）、身份映射（Identity Map）、脏检查 | 直接构造并执行参数化 SQL |
| 典型场景 | 单条业务 CRUD、表关系导航、级联操作 | 批量导入、条件原子更新（`age = age + 1`）、复杂报表/聚合 |

### 2.0 与 1.x 的关键差异

| 特性 | 1.x 旧写法（不再使用） | 2.0 标准写法（本教程统一采用） |
| --- | --- | --- |
| 声明基类 | `Base = declarative_base()` | `class Base(DeclarativeBase): pass` |
| 列声明与类型 | `name = Column(String(30), nullable=False)` | `name: Mapped[str] = mapped_column(String(30))` |
| 查询入口 | `session.query(User).filter(...)` | `session.scalars(select(User).where(...))` |
| 事务提交 | 默认隐式提交（`autocommit` 模式已移除） | 统一显式 `commit()` 或 `with session.begin():` |
| 执行统一性 | ORM 与 Core 查询 API 分离 | Core 与 ORM 共享 `select()` / `insert()` / `update()` / `delete()` |

## 本节小结

- 关系型数据库通过 Schema 约束、索引、ACID 事务和并发锁保障数据可靠。
- SQLAlchemy 分为 **ORM 层**（对象映射与状态追踪）和 **Core 层**（SQL 表达式与批量操作），底层经 Dialect 与 DBAPI 驱动通信。
- 2.0 版本以 `DeclarativeBase`、`Mapped`、`mapped_column` 和 `select()` 统一了同步、异步及 Core/ORM 写法。
