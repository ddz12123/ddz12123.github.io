---
sidebar_position: 0
---

# GORM 教程

GORM 是 Go 生态最常用的 ORM 框架：用 Go 结构体映射数据库表，用链式 API 生成并执行 SQL。本教程以 **MySQL** 为主（也可替换为 SQLite 本地练手），覆盖连接配置、增删改查、事务、**完整表关系（一对一 / 一对多 / 多对多 / 自定义中间表 / 预加载与过滤）**、原生 SQL 与调试。

前置要求：Go 基础语法与错误处理（[Go 教程](../go/)）、MySQL 基本操作（[MySQL 教程](../mysql/)）。

## 目录

### 第 1 章 快速入门
- [1.1 认识 GORM 与连接数据库](01-快速入门/01-认识GORM与连接数据库.md) —— ORM 概念、MySQL 连接池、日志、模型定义、`AutoMigrate`

### 第 2 章 增删改查
- [2.1 插入数据 Create](02-增删改查/01-Create新增数据.md) —— 单条/批量/分批、零值与 `default`、字段控制、Upsert
- [2.2 查询基础](02-增删改查/02-查询基础.md) —— `First`/`Take`/`Last`/`Find`、`Where` 零值坑、`Or`/`Not`、查不到与条件累积
- [2.3 查询进阶](02-增删改查/03-查询进阶.md) —— `Select`/`Omit`/`Scan`、排序白名单、分页、`Count`/`Pluck`、分组聚合、子查询
- [2.4 更新与删除](02-增删改查/04-更新与删除.md) —— `Update`/`Updates`/`Save`、零值更新、`gorm.Expr`、软删除与唯一索引冲突

### 第 3 章 事务与关联（重点）
- [3.1 事务](03-事务与关联/01-事务.md) —— 闭包事务、手动事务、`SavePoint`、默认事务
- [3.2 关联关系总览](03-事务与关联/02-关联操作.md) —— 一眼看懂一对一、一对多、多对多及外键归属
- [3.3 一对一关系（Has One / Belongs To）](03-事务与关联/03-一对一关系.md) —— `User ↔ UserProfile` 建模、唯一外键、约束与完整 CRUD
- [3.4 一对多关系（Has Many / Belongs To）](03-事务与关联/04-一对多关系.md) —— `User ↔ Order ↔ OrderItem` 建模、嵌套查询与防循环 JSON
- [3.5 多对多关系（Many To Many）](03-事务与关联/05-多对多关系.md) —— `User ↔ Role` 中间表、自定义外键、`SetupJoinTable` 附加字段与 RBAC 查询
- [3.6 Preload、Joins 与 Association](03-事务与关联/06-关联查询与Association.md) —— 防 N+1、条件预加载、关联 API、级联创建与级联删除

### 第 4 章 原生 SQL、调试与实战
- [4.1 原生 SQL、错误处理与调试](04-原生SQL与调试/01-原生SQL错误处理与调试.md) —— `Raw`/`Exec`、`WithContext`、Hooks、Scopes、`Debug`/`DryRun`/`ToSQL` 与速查表
- [4.2 接入 Gin 实战：实现 TodoRepository](04-原生SQL与调试/02-接入Gin实战.md) —— 依赖注入 `*gorm.DB`、`WithContext(ctx)`、`404`/`409` 错误翻译与分层衔接

## 延伸阅读

- 搭配 Web 框架实战：[Gin 教程](../gin/)
- GORM 官方中文文档：<https://gorm.io/zh_CN/docs/>
