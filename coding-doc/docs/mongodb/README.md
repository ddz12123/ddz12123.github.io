---
sidebar_position: 0
---

# MongoDB 入门教程

文档数据库 MongoDB 的入门教程：核心概念、文档建模、增删改查、索引、聚合、事务，以及用户权限与备份恢复。示例统一使用 `mongodb_tutorial` 数据库与 `users`、`posts`、`comments` 集合，命令行工具为 `mongosh`。

## 前置知识

| 内容 | 要求 |
| --- | --- |
| JSON | 知道 `{ "name": "张三" }` 的键值结构 |
| 终端 | 会执行 `docker run`、`mongosh` 等命令 |
| 数据库 | 知道关系型数据库的库、表、行概念，便于对照理解集合与文档 |

## 环境

- MongoDB 8.x（本地用 Docker 启动，见 [1.2 安装与连接 MongoDB](01-入门准备/02-安装与连接MongoDB.md)）
- 客户端 `mongosh`
- 示例数据库 `mongodb_tutorial`，集合 `users`、`posts`、`comments`

## 目录

### 第 1 章 入门准备

| 小节 | 内容 |
| --- | --- |
| [1.1 认识 MongoDB 与文档数据库](01-入门准备/01-认识MongoDB与文档数据库.md) | 文档模型、层级、适用场景 |
| [1.2 安装与连接 MongoDB](01-入门准备/02-安装与连接MongoDB.md) | Docker 启动、mongosh 连接与常用命令 |
| [1.3 数据库、集合与文档](01-入门准备/03-数据库集合与文档.md) | database / collection / document、`_id`、命名约定 |

### 第 2 章 文档模型设计

| 小节 | 内容 |
| --- | --- |
| [2.1 BSON 与常用数据类型](02-文档模型设计/01-BSON与常用数据类型.md) | BSON 类型、ObjectId、日期、数组与嵌套字段查询 |
| [2.2 文档结构设计](02-文档模型设计/02-文档结构设计.md) | 从接口响应反推文档、字段命名、公共字段、文档大小控制 |
| [2.3 内嵌与引用](02-文档模型设计/03-内嵌与引用.md) | 内嵌与引用的取舍、判断标准 |

### 第 3 章 增删改查

| 小节 | 内容 |
| --- | --- |
| [3.1 insertOne 与 insertMany](03-增删改查/01-insertOne与insertMany.md) | 新增单个与批量文档、手动指定 `_id` |
| [3.2 find 与 findOne 查询](03-增删改查/02-find与findOne查询.md) | 条件查询、嵌套与数组字段、投影基础 |
| [3.3 条件、排序、分页与投影](03-增删改查/03-条件排序分页与投影.md) | 比较操作符、$or、sort/skip/limit、投影、正则 |
| [3.4 update 与 delete](03-增删改查/04-update与delete.md) | $set、$inc、$push/$addToSet、批量更新、软删除 |

### 第 4 章 索引、聚合与事务

| 小节 | 内容 |
| --- | --- |
| [4.1 索引基础](04-索引聚合与事务/01-索引基础.md) | 单字段、唯一、复合索引，看执行计划 explain |
| [4.2 聚合管道](04-索引聚合与事务/02-聚合管道.md) | $match、$group、$project、$lookup 与 $unwind |
| [4.3 事务基础](04-索引聚合与事务/03-事务基础.md) | 单文档原子性、事务适用范围与环境要求 |

### 第 5 章 安全、备份与后端使用

| 小节 | 内容 |
| --- | --- |
| [5.1 用户权限与连接字符串](05-安全备份与后端使用/01-用户权限与连接字符串.md) | 连接字符串、创建业务用户、内置角色 |
| [5.2 导入导出与备份恢复](05-安全备份与后端使用/02-导入导出与备份恢复.md) | mongoexport/import、mongodump/restore |
| [5.3 后端项目使用建议](05-安全备份与后端使用/03-后端项目使用建议.md) | 连接管理、超时、索引与错误处理、目录分层 |

### 附录

| 小节 | 内容 |
| --- | --- |
| [附录 A：常用命令速查](附录/01-常用命令速查.md) | 连接、CRUD、操作符、索引、聚合与备份速查 |
| [附录 B：常见问题](附录/02-常见问题.md) | 高频错误与处理 |

## 官方资料

- MongoDB 官方文档：<https://www.mongodb.com/docs/>
- MongoDB Shell（mongosh）：<https://www.mongodb.com/docs/mongodb-shell/>
- Docker 安装 MongoDB：<https://www.mongodb.com/docs/manual/tutorial/install-mongodb-community-with-docker/>
