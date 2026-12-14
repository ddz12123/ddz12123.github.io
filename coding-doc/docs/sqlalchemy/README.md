---
sidebar_position: 0
---

# SQLAlchemy 2.0 零基础教程

> 一份**纯 SQLAlchemy 2.0** 的新手教程：不混 Web 框架，全部使用 2.0 现代语法（`DeclarativeBase`、`Mapped`、`select()`），每个知识点配完整可运行代码与真实输出。

- 环境要求：Python 3.10+、SQLAlchemy 2.0+（示例基于 Python 3.12、SQLAlchemy 2.1.10、Alembic 1.20.1 实测）。
- 示例默认使用 `sqlite:///:memory:`，零配置直接跑，也可按 2.1 的 URL 格式切换 MySQL / PostgreSQL。

:::note
网上很多旧教程使用 SQLAlchemy 1.x 的 `declarative_base()` 和 `session.query()`，本教程统一使用官方推荐的 2.0 写法。
:::

## 目录

### 第 1 章 入门准备（`01-入门准备/`）

| 文件 | 内容 |
|------|------|
| [1.1 什么是数据库、SQL 和 ORM](01-入门准备/01-什么是数据库SQL和ORM.md) | 表/行/列、SQL、ORM 核心概念 |
| [1.2 环境搭建与安装](01-入门准备/02-环境搭建与安装.md) | 虚拟环境、安装 `sqlalchemy`、常用数据库驱动 |
| [1.3 第一个 SQLAlchemy 程序](01-入门准备/03-第一个SQLAlchemy程序.md) | 建表、增删改查最小完整例子与逐行解释 |

### 第 2 章 核心基础（`02-核心基础/`）

| 文件 | 内容 |
|------|------|
| [2.1 Engine 数据库连接](02-核心基础/01-Engine数据库连接.md) | 连接 URL、`echo`、连接池、`text()` 原生参数化 SQL |
| [2.2 定义模型](02-核心基础/02-定义模型.md) | `DeclarativeBase`、`Mapped`、`mapped_column`、约束与索引 |
| [2.3 Session 会话详解](02-核心基础/03-Session会话详解.md) | `sessionmaker`、对象生命周期、`flush`/`commit`/`rollback` |
| [2.4 字段类型与列参数](02-核心基础/04-字段类型与列参数.md) | 常用类型、`Numeric` 精度、`default` vs `server_default`、JSON/Enum |

### 第 3 章 增删改查（`03-增删改查/`）

| 文件 | 内容 |
|------|------|
| [3.1 插入数据](03-增删改查/01-插入数据.md) | `add`/`add_all`、拿自增 ID、`insert()` 批量与唯一冲突 |
| [3.2 查询数据](03-增删改查/02-查询数据.md) | `select()`、`get()`、`scalars()` vs `execute()`、结果提取方法 |
| [3.3 过滤、排序与分页](03-增删改查/03-过滤排序分页.md) | `where` 组合条件、`in_`/`like`/`is_`、动态过滤、`limit`/`offset` |
| [3.4 更新与删除](03-增删改查/04-更新与删除.md) | 改属性提交、Core `update()`/`delete()`、行删除与常见坑 |

### 第 4 章 表关系（`04-表关系/`）

| 文件 | 内容 |
|------|------|
| [4.1 一对多关系](04-表关系/01-一对多关系.md) | `ForeignKey`、`relationship`、`back_populates`、级联删除 |
| [4.2 一对一关系](04-表关系/02-一对一关系.md) | 唯一外键与双向关联、`User` ↔ `Profile` |
| [4.3 多对多关系](04-表关系/03-多对多关系.md) | `secondary` 关联表、带附加字段的关联对象模式 |
| [4.4 关系加载策略与 N+1 问题](04-表关系/04-关系加载策略.md) | N+1 真实 SQL、`selectinload`、`joinedload` |

### 第 5 章 进阶主题（`05-进阶主题/`）

| 文件 | 内容 |
|------|------|
| [5.1 连接查询与聚合统计](05-进阶主题/01-连接查询与聚合.md) | `join`/`outerjoin`、`func` 聚合、`group_by`/`having`、子查询 |
| [5.2 事务处理](05-进阶主题/02-事务处理.md) | `session.begin()`、回滚验证、保存点、乐观锁 |
| [5.3 Alembic 数据库迁移](05-进阶主题/03-Alembic数据库迁移.md) | 初始化、配置、自动生成、升级与回滚 |
| [5.4 异步 SQLAlchemy](05-进阶主题/04-异步SQLAlchemy.md) | `create_async_engine`、`AsyncSession`、`MissingGreenlet` 避坑 |

### 附录（`附录/`）

| 文件 | 内容 |
|------|------|
| [附录 A：常见错误与解决](附录/A-常见错误与解决.md) | 2.0 常见报错、原因与修复 |
| [附录 B：SQLAlchemy 2.0 语法速查表](附录/B-语法速查表.md) | 连接、模型、CRUD、关系、事务与迁移速查 |

## 延伸阅读

- 需要用 SQLAlchemy 给 Web 接口提供数据库支持？可搭配学习 [FastAPI 教程](../fastapi/)。
- SQL 语法不熟可配合 [MySQL 教程](../mysql/)；官方英文文档：[SQLAlchemy 2.0 Documentation](https://docs.sqlalchemy.org/en/20/)
