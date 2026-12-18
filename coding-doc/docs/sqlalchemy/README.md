---
sidebar_position: 0
---

# SQLAlchemy 2.0 教程

一份面向新手与工程实战的 **SQLAlchemy 2.0** 教程：统一使用现代 2.0 写法（`DeclarativeBase`、`Mapped`、`mapped_column`、`select()`），不依赖历史 1.x 包袱，覆盖**连接与连接池、模型与约束、Session 生命周期、完整 CRUD、表关系与 N+1 治理、事务、Alembic 迁移、异步 SQLAlchemy**，并在最后一节完整演示如何接入 **FastAPI**。

- 环境要求：Python 3.10+、SQLAlchemy 2.0+（示例兼容 SQLAlchemy 2.0 / 2.1，迁移章节基于 Alembic 1.x）。
- 默认使用 `sqlite:///:memory:` 零配置开跑，也可以按 2.1 的 URL 格式随时切换 MySQL / PostgreSQL。

> **说明**：SQLAlchemy 1.x 的 `declarative_base()`、`session.query()`、`autocommit` 模式已过时。2.0 用 `select()` 统一了同步、异步及 Core/ORM 查询语义，配合 `Mapped[...]` 实现静态类型校验。

## 学习路线

```mermaid
flowchart LR
    C1["第 1 章<br/>入门准备"] --> C2["第 2 章<br/>核心基础<br/>Engine / Model / Session"]
    C2 --> C3["第 3 章<br/>增删改查<br/>select / filter / update"]
    C3 --> C4["第 4 章<br/>表关系与 N+1<br/>selectinload / joinedload"]
    C4 --> C5["第 5 章<br/>进阶与实战<br/>聚合 / 事务 / 异步 / FastAPI"]
    C5 --> C6["第 6 章<br/>Alembic 数据库迁移<br/>入门 / 日常 / 盲区 / 协作"]
```

## 目录

### 第 1 章 入门准备（`01-入门准备/`）

| 文件 | 内容 |
| --- | --- |
| [1.1 什么是数据库、SQL 和 ORM](01-入门准备/01-什么是数据库SQL和ORM.md) | 表/行/列、SQL 与 ORM、Core 与 ORM 分层架构 |
| [1.2 环境搭建与安装](01-入门准备/02-环境搭建与安装.md) | 虚拟环境、安装 `sqlalchemy`、各数据库驱动与验证 |
| [1.3 第一个 SQLAlchemy 程序](01-入门准备/03-第一个SQLAlchemy程序.md) | 零配置内存 SQLite 完整增删改查与核心对象拆解 |

### 第 2 章 核心基础（`02-核心基础/`）

| 文件 | 内容 |
| --- | --- |
| [2.1 Engine 数据库连接](02-核心基础/01-Engine数据库连接.md) | 连接 URL、连接池、`echo` 日志、`text()` 参数化原生 SQL |
| [2.2 定义模型](02-核心基础/02-定义模型.md) | `DeclarativeBase`、`Mapped`、`mapped_column`、联合约束与索引 |
| [2.3 Session 会话详解](02-核心基础/03-Session会话详解.md) | 对象生命周期、`flush`/`commit`/`rollback`、`DetachedInstanceError` |
| [2.4 字段类型与列参数](02-核心基础/04-字段类型与列参数.md) | 常用类型、`Numeric` 金额精度、`default` vs `server_default`、JSON/Enum |

### 第 3 章 增删改查（`03-增删改查/`）

| 文件 | 内容 |
| --- | --- |
| [3.1 插入数据](03-增删改查/01-插入数据.md) | `add`/`add_all`、`flush` 拿 ID、Core `insert()` 批量与冲突处理 |
| [3.2 查询数据](03-增删改查/02-查询数据.md) | `get()`、`select()`、`scalars()` vs `execute()`、结果提取方式 |
| [3.3 过滤、排序与分页](03-增删改查/03-过滤排序分页.md) | `where` 组合条件、空值判断、动态查询、排序白名单与标准分页 |
| [3.4 更新与删除](03-增删改查/04-更新与删除.md) | ORM 单条修改、Core 批量 `update()`/`delete()`、`returning()` 与常见坑 |

### 第 4 章 表关系（`04-表关系/`）

| 文件 | 内容 |
| --- | --- |
| [4.1 一对多关系](04-表关系/01-一对多关系.md) | `ForeignKey`、`relationship`、`back_populates`、级联删除与 ER 图 |
| [4.2 一对一关系](04-表关系/02-一对一关系.md) | 唯一外键与双向关联、`Member` ↔ `Profile` |
| [4.3 多对多关系](04-表关系/03-多对多关系.md) | `secondary` 纯关联表、带附加字段的关联对象模式 |
| [4.4 关系加载策略与 N+1 问题](04-表关系/04-关系加载策略.md) | N+1 实测计数、`selectinload`、`joinedload` 与选型决策图 |

### 第 5 章 进阶与实战（`05-进阶主题/`）

| 文件 | 内容 |
| --- | --- |
| [5.1 连接查询与聚合统计](05-进阶主题/01-连接查询与聚合.md) | `join`/`outerjoin`、`func` 聚合、`group_by`/`having` 与子查询 |
| [5.2 事务处理](05-进阶主题/02-事务处理.md) | `session.begin()`、转账回滚、保存点 `begin_nested()`、乐观锁与行锁 |
| [5.3 异步 SQLAlchemy](05-进阶主题/03-异步SQLAlchemy.md) | `create_async_engine`、`AsyncSession`、`MissingGreenlet` 彻底避坑 |
| [5.4 接入 FastAPI 实战](05-进阶主题/04-接入FastAPI实战.md) | 把 FastAPI 5.1 的内存 TodoStore 替换为 SQLAlchemy 2.0 Repository |

### 第 6 章 Alembic 数据库迁移（`06-Alembic数据库迁移/`）

| 文件 | 内容 |
| --- | --- |
| [6.1 为什么需要 Alembic 与第一个迁移](06-Alembic数据库迁移/01-为什么需要Alembic与快速上手.md) | `create_all()` 痛点、初始化目录、只改 2 处配置跑通首个迁移 |
| [6.2 日常迁移流程：加字段、改表与回滚](06-Alembic数据库迁移/02-日常迁移流程与常用命令.md) | 二次变更、版本链表、SQLite `render_as_batch=True`、回滚与 8 条命令 |
| [6.3 进阶配置、自动生成盲区与数据迁移](06-Alembic数据库迁移/03-env配置与自动生成盲区.md) | 环境变量 URL、约束命名、列/表改名与非空列盲区、手写数据回填 |
| [6.4 异步项目、FastAPI 集成与团队协作](06-Alembic数据库迁移/04-异步项目与团队协作实战.md) | 异步模板对比、禁用 `create_all()`、`merge heads` 冲突与老库接管 |

### 附录（`附录/`）

| 文件 | 内容 |
| --- | --- |
| [附录 A：常见错误与解决](附录/A-常见错误与解决.md) | SQLAlchemy 2.0 高频报错关键词速查 |
| [附录 B：SQLAlchemy 2.0 语法速查表](附录/B-语法速查表.md) | 连接、模型、CRUD、关系、事务、Alembic 一页速查 |

## 延伸阅读

- 前置 Python 基础：[Python 教程](../python/)（尤其是面向对象与异常处理）
- 搭配 Web 框架实战：[FastAPI 教程](../fastapi/)
- SQL 底层知识：[MySQL 教程](../mysql/)；官方文档：[SQLAlchemy 2.0 Documentation](https://docs.sqlalchemy.org/en/20/)
