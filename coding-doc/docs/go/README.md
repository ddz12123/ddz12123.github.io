---
sidebar_position: 0
---

# Go 语言新手入门教程

> 一份写给**第一次接触 Go 语言**的新手的完整教程。不需要你有任何 Go 基础，只要会用电脑、了解一点点编程的基本概念（比如什么是变量）就可以开始。

## 目录

### 第一章：入门准备（01-入门准备）

| 文件 | 内容 |
|------|------|
| [1.1 认识 Go 语言](01-入门准备/01-what-is-go.md) | Go 是什么、为什么学 Go、Go 能做什么 |
| [1.2 安装 Go 开发环境](01-入门准备/02-install.md) | Windows / macOS / Linux 安装、配置编辑器 |
| [1.3 第一个程序 Hello World](01-入门准备/03-hello-world.md) | 写出并运行你的第一个 Go 程序、逐行解释 |
| [1.4 Go 命令与模块初识](01-入门准备/04-go-toolchain.md) | go run / build / mod 等常用命令 |

### 第二章：基础语法（02-基础语法）

| 文件 | 内容 |
|------|------|
| [2.1 变量与常量](02-基础语法/01-variables-constants.md) | 变量声明的几种方式、常量、iota |
| [2.2 基本数据类型](02-基础语法/02-data-types.md) | 整数、浮点数、布尔、字符串、类型转换 |
| [2.3 运算符](02-基础语法/03-operators.md) | 算术、比较、逻辑运算符 |
| [2.4 流程控制](02-基础语法/04-flow-control.md) | if / for / switch，Go 只有一种循环 |
| [2.5 函数](02-基础语法/05-functions.md) | 函数定义、多返回值、defer |

### 第三章：复合数据类型（03-复合数据类型）

| 文件 | 内容 |
|------|------|
| [3.1 数组与切片](03-复合数据类型/01-arrays-slices.md) | 数组、切片（最常用的数据结构）、append |
| [3.2 map 映射](03-复合数据类型/02-maps.md) | 键值对、增删改查、遍历 |
| [3.3 结构体](03-复合数据类型/03-structs.md) | 自定义类型、字段、嵌套 |
| [3.4 指针](03-复合数据类型/04-pointers.md) | 新手也能懂的指针讲解 |

### 第四章：方法、接口与错误处理（04-方法与接口）

| 文件 | 内容 |
|------|------|
| [4.1 方法](04-方法与接口/01-methods.md) | 给类型绑定行为、值接收者与指针接收者 |
| [4.2 接口](04-方法与接口/02-interfaces.md) | Go 最有特色的设计、鸭子类型 |
| [4.3 错误处理](04-方法与接口/03-error-handling.md) | error、errors 包、panic 与 recover |
| [4.4 泛型入门](04-方法与接口/04-generics.md) | Go 1.18+ 的泛型基础 |

### 第五章：并发编程（05-并发编程）

| 文件 | 内容 |
|------|------|
| [5.1 goroutine：轻量级并发](05-并发编程/01-goroutines.md) | 轻量级并发、Go 的招牌能力 |
| [5.2 channel 通道](05-并发编程/02-channels.md) | goroutine 之间的通信 |
| [5.3 sync 与并发安全](05-并发编程/03-sync.md) | WaitGroup、Mutex、常见并发陷阱 |
| [5.4 context：让任务能说停就停](05-并发编程/04-context.md) | 取消信号、超时与 ctx 传递 |

### 第六章：工程实践（06-项目实战）

| 文件 | 内容 |
|------|------|
| [6.1 包与模块管理](06-项目实战/01-packages-modules.md) | 多文件多包组织代码、go mod 详解 |
| [6.2 单元测试](06-项目实战/02-testing.md) | go test、表驱动测试 |
| [6.3 常用标准库速览](06-项目实战/03-stdlib.md) | fmt / strings / strconv / time / os / json / HTTP 客户端 |

### 第七章：GORM 数据库操作（07-GORM数据库操作）

| 文件 | 内容 |
|------|------|
| [7.1 认识 GORM 与连接数据库](07-GORM数据库操作/01-gorm-intro.md) | ORM 概念、安装连接 MySQL、定义模型、自动建表 |
| [7.2 插入数据](07-GORM数据库操作/02-create.md) | Create 单条/批量、字段控制、主键回填、Upsert |
| [7.3 查询基础](07-GORM数据库操作/03-query-basic.md) | First/Find、Where 条件、零值坑、查不到的处理 |
| [7.4 查询进阶](07-GORM数据库操作/04-query-advanced.md) | 排序分页、Count/Pluck/Scan、分组聚合、子查询 |
| [7.5 更新与删除](07-GORM数据库操作/05-update-delete.md) | Update/Updates/Save、零值更新坑、软删除 |
| [7.6 事务](07-GORM数据库操作/06-transaction.md) | 闭包事务、手动事务、SavePoint |
| [7.7 关联操作](07-GORM数据库操作/07-associations.md) | 多对多声明、Preload、Association、Joins |
| [7.8 原生 SQL 与调试](07-GORM数据库操作/08-raw-sql-debug.md) | Raw/Exec、错误处理、Hooks、Scope、调试与速查表 |

## 官方资料

- 官方教程 [A Tour of Go](https://go.dev/tour/)（可作复习）
- 官方文档 [go.dev/doc](https://go.dev/doc/)
- [Go by Example](https://gobyexample.com/)（大量小示例）
- [GORM 官方中文文档](https://gorm.io/zh_CN/docs/)（第七章的完整手册）
- [Gin 框架教程](../gin/) —— 学完 Go 基础后，用 Gin 把接口写出来（本目录 GORM 章节的天然搭档）
