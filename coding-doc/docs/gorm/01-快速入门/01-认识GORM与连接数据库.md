# 1.1 认识 GORM 与连接数据库

把数据存在本地 JSON 文件里，单机小规模使用没问题，但有几个缺点：数据量大时每次整文件读写越来越慢；多个人同时用会互相覆盖；按条件查询只能手动遍历。直写 SQL 处理这些没问题，但结果集要手动映射到结构体，且拼字符串容易 SQL 注入。

**ORM（对象关系映射）** 用操作 Go 结构体的方式操作数据库表，SQL 由框架生成：

| 你写的 Go 代码 | GORM 生成的 SQL |
|------|------|
| `DB.Create(&user)` | `INSERT INTO users (…) VALUES (…)` |
| `DB.First(&user, 10)` | `SELECT * FROM users WHERE id = 10 LIMIT 1` |

GORM 是 Go 生态最流行的 ORM，中文文档：<https://gorm.io/zh_CN/docs/>。

## 安装与连接 MySQL

安装 GORM 本体与 MySQL 驱动，把初始化单独放在 `db` 包，暴露全局 `DB`：

```bash
go get gorm.io/gorm
go get gorm.io/driver/mysql
```

```go
// db/db.go
package db

import (
    "gorm.io/driver/mysql"
    "gorm.io/gorm"
)

var DB *gorm.DB // 全局句柄，全项目共用

func Init() error {
    dsn := "root:123456@tcp(127.0.0.1:3306)/gotest?charset=utf8mb4&parseTime=True&loc=Local"
    db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
    if err != nil {
        return err
    }
    DB = db
    return nil
}
```

DSN（数据源名称）各段含义：

| 片段 | 含义 |
|------|------|
| `root:123456` | 用户名:密码 |
| `tcp(127.0.0.1:3306)` | MySQL 地址与端口 |
| `/gotest` | 数据库名，须预先建好：`CREATE DATABASE gotest CHARACTER SET utf8mb4` |
| `charset=utf8mb4` | 字符集，存 emoji 须用 utf8mb4 |
| `parseTime=True` | 数据库时间值自动转 `time.Time`，有时间字段必须加 |
| `loc=Local` | 时间按本地时区解析 |

`main.go` 接线：

```go
// main.go
package main

import (
    "fmt"
    "log"

    "myapp/db"
)

func main() {
    if err := db.Init(); err != nil {
        log.Fatal("数据库连接失败：", err)
    }
    fmt.Println("数据库连接成功")
}
```

`gorm.Open` 会实际 ping 数据库，连不上立即报错。

## 定义模型

一个 struct 对应一张表。本教程使用两个模型：

```go
// model/user.go
package model

import (
    "time"

    "gorm.io/gorm"
)

type User struct {
    ID          uint           `gorm:"primaryKey" json:"id"`
    Username    string         `gorm:"size:64;uniqueIndex" json:"username"` // varchar(64)，唯一索引
    Password    string         `json:"-"`
    Nickname    string         `gorm:"size:64" json:"nickname"`
    Status      int            `gorm:"default:1" json:"status"` // 取零值插入时省略，走库默认值 1（2.1 细讲）
    LoginCount  int            `json:"loginCount"`
    LastLoginAt *time.Time     `json:"lastLoginAt"`
    CreatedAt   time.Time      `json:"createdAt"`
    UpdatedAt   time.Time      `json:"updatedAt"`
    DeletedAt   gorm.DeletedAt `gorm:"index" json:"-"` // 有它则启用软删除（2.4 讲）
}
```

```go
// model/role.go
package model

type Role struct {
    ID          uint   `gorm:"primaryKey" json:"id"`
    Name        string `gorm:"size:64;uniqueIndex" json:"name"`
    Description string `gorm:"size:255" json:"description"`
    Sort        int    `json:"sort"`
}
```

常用字段标签（`gorm:"…"` 内多个标签用分号隔开）：

| 标签 | 作用 |
|------|------|
| `primaryKey` | 设为主键 |
| `size:64` | 字符串长度（生成 varchar(64)） |
| `uniqueIndex` | 唯一索引 |
| `index` | 普通索引 |
| `column:user_name` | 指定列名 |
| `default:1` | 数据库默认值 |
| `-` | GORM 忽略该字段 |

`json` tag 与 `gorm` tag 互不影响：`json:"-"` 只影响序列化（如 API 不输出密码），GORM 仍读写该字段；让 GORM 忽略字段须写 `gorm:"-"`。

## 结构体到表的映射规则

不写 tag 时 GORM 按规则起名：

| 结构体 | 表/列 | 规则 |
|------|------|------|
| `type User struct` | `users` | 表名 = 结构体名蛇形复数 |
| `type UserRole struct` | `user_roles` | 驼峰拆词加下划线 |
| `ID` 字段 | `id` | 名叫 `ID` 自动作主键 |
| `CreatedAt` | `created_at` | 特殊名，插入时自动填当前时间 |
| `UpdatedAt` | `updated_at` | 特殊名，插入/更新时自动刷新 |
| `DeletedAt gorm.DeletedAt` | `deleted_at` | 特殊名，有它则启用软删除 |
| `Nickname` | `nickname` | 驼峰转蛇形 |

改名方法：实现 `TableName()` 改表名，`gorm:"column:..."` 改列名：

```go
func (User) TableName() string { return "t_users" } // 改表名

type User struct {
    Name string `gorm:"column:user_name"` // 改列名
}
```

## 自动建表：AutoMigrate

无需手写 `CREATE TABLE`：

```go
db.DB.AutoMigrate(&model.User{}, &model.Role{})
```

- 按 struct 建表、补列、补索引；
- 只增不删列：新增字段会加列，删字段不会删已有列，残留列须手动清理；但尺寸/精度/可空性/默认值变化会 ALTER 已有列，改列宽前留意存量数据；
- 幂等：重复执行结果相同，项目启动时调用一次。

```go
DB.Migrator().HasTable("users") // 检查表是否存在
```

## 链式调用

GORM 操作分两类方法：

| 类别 | 方法 | 作用 |
|------|------|------|
| 条件方法（可叠加） | `Where`、`Select`、`Order`、`Limit`、`Joins`、`Preload`… | 只登记条件，不执行 SQL |
| 终结方法（触发执行） | `Find`、`First`、`Create`、`Update`、`Delete`、`Count`… | 生成并执行 SQL |

```go
// 条件一路叠加，最后由 Find 执行
DB.Where("status = ?", 1).Order("id DESC").Limit(10).Find(&users)
// SELECT * FROM users WHERE status = 1 ORDER BY id DESC LIMIT 10
```

每个条件方法都返回 `*gorm.DB`，可一直链式调用；执行结果的 `.Error` 为错误信息，`.RowsAffected` 为影响行数。

## 注意事项

| 现象 | 原因 | 解决 |
|------|------|------|
| 读时间字段报 `unsupported Scan` 之类错误 | DSN 忘了 `parseTime=True` | 补上该参数 |
| 报 `Error 1146: Table 'xxx' doesn't exist` | 忘了 `AutoMigrate`，或连错库 | 启动时先迁移并检查库名 |
| 报 `Error 1049: Unknown database` | 库未建（DSN 里的库须已存在） | 先执行 `CREATE DATABASE gotest CHARACTER SET utf8mb4` |
| 密码字段被 API 输出 | 误以 `json:"-"` 会让 GORM 忽略字段 | `json` 与 `gorm` 是两套 tag，互不影响 |
| 中文/emoji 存进去变问号 | DSN 或库字符集不是 utf8mb4 | DSN 加 `charset=utf8mb4`，建库时同样指定 |
