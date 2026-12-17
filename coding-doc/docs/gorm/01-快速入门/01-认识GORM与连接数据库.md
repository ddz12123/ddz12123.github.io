# 1.1 认识 GORM 与连接数据库

ORM（对象关系映射）让你用操作 Go 结构体的方式操作数据库表，SQL 由框架自动生成并使用 `?` 参数化占位符防注入：

| 你写的 Go 代码 | GORM 生成的 SQL |
| --- | --- |
| `db.Create(&user)` | `INSERT INTO users (...) VALUES (...)` |
| `db.First(&user, 10)` | `SELECT * FROM users WHERE id = 10 ORDER BY id LIMIT 1` |

## 学习路线

```mermaid
flowchart LR
    C1["第 1 章<br/>连接 / 模型 / AutoMigrate"] --> C2["第 2 章<br/>增删改查 / 分页 / 软删除"]
    C2 --> C3["第 3 章<br/>事务 / 表关系 / 防 N+1"]
    C3 --> C4["第 4 章<br/>原生 SQL / 调试 / 接入 Gin"]
```

## 1. 安装依赖

```bash
mkdir mygorm
cd mygorm
go mod init mygorm
go get gorm.io/gorm
go get gorm.io/driver/mysql
```

> 本地没装 MySQL 也能练手：把驱动换成 SQLite（`go get gorm.io/driver/sqlite`），把 `mysql.Open(dsn)` 换成 `sqlite.Open("test.db")`，除少数 MySQL 专属语法（如 `ON DUPLICATE KEY UPDATE`）外其余 API 完全一致。

## 2. 连接 MySQL（含连接池、日志、错误翻译）

先在 MySQL 建好数据库：

```sql
CREATE DATABASE gotest CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

DSN 各段含义：

| 片段 | 含义 |
| --- | --- |
| `root:123456` | 用户名:密码（生产环境务必从环境变量读取） |
| `tcp(127.0.0.1:3306)` | MySQL 地址与端口 |
| `/gotest` | 数据库名（必须提前存在） |
| `charset=utf8mb4` | 字符集，支持中文和 emoji |
| `parseTime=True` | 把时间列解析成 `time.Time`（有时间字段必加） |
| `loc=Local` | 按本地时区解析时间 |

初始化数据库 `db/db.go`：

```go
package db

import (
	"log"
	"os"
	"time"

	"gorm.io/driver/mysql"
	"gorm.io/gorm"
	"gorm.io/gorm/logger"
)

var DB *gorm.DB

func Init(dsn string) error {
	newLogger := logger.New(
		log.New(os.Stdout, "\r\n", log.LstdFlags),
		logger.Config{
			SlowThreshold:             200 * time.Millisecond, // 超过 200ms 视为慢 SQL
			LogLevel:                  logger.Info,            // 生产环境改为 logger.Warn
			IgnoreRecordNotFoundError: true,                   // 不把 ErrRecordNotFound 当红字报错刷屏
			Colorful:                  true,
		},
	)

	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger:         newLogger,
		TranslateError: true, // 把唯一键冲突等数据库错误翻译为 gorm.ErrDuplicatedKey
	})
	if err != nil {
		return err
	}

	// 配置底层连接池（生产必配）
	sqlDB, err := db.DB()
	if err != nil {
		return err
	}
	sqlDB.SetMaxIdleConns(10)           // 最大空闲连接数
	sqlDB.SetMaxOpenConns(50)           // 最大打开连接数
	sqlDB.SetConnMaxLifetime(time.Hour) // 单个连接最长复用时间

	DB = db
	return nil
}
```

## 3. 定义模型与常用标签

一个 Go 结构体对应一张表（本教程后续章节统一沿用 `User`、`Role` 等核心模型）：

```go
// model/models.go
package model

import (
	"time"

	"gorm.io/gorm"
)

type User struct {
	ID          uint           `gorm:"primaryKey" json:"id"`
	Username    string         `gorm:"size:64;not null;uniqueIndex" json:"username"`
	Password    string         `gorm:"size:128;not null" json:"-"` // json:"-" 不影响 GORM 读写
	Nickname    string         `gorm:"size:64" json:"nickname"`
	Status      int            `gorm:"not null;default:1" json:"status"`
	LoginCount  int            `gorm:"not null;default:0" json:"login_count"`
	LastLoginAt *time.Time     `json:"last_login_at"`
	CreatedAt   time.Time      `json:"created_at"`
	UpdatedAt   time.Time      `json:"updated_at"`
	DeletedAt   gorm.DeletedAt `gorm:"index" json:"-"` // 存在即启用软删除
}

type Role struct {
	ID          uint   `gorm:"primaryKey" json:"id"`
	Name        string `gorm:"size:64;not null;uniqueIndex" json:"name"`
	Description string `gorm:"size:255" json:"description"`
	Sort        int    `gorm:"not null;default:0" json:"sort"`
}
```

> 说明：GORM 内置了 `gorm.Model` 结构体（含 `ID`、`CreatedAt`、`UpdatedAt`、`DeletedAt` 四个字段），不想重复写可以直接匿名嵌入，不想用软删除则自己列出字段即可。

常用 `gorm` 标签速查（多个标签用分号 `;` 分隔）：

| 标签 | 作用 |
| --- | --- |
| `primaryKey` | 主键 |
| `autoIncrement` | 自增（整数主键默认开启） |
| `column:user_name` | 指定列名 |
| `type:varchar(100)` / `size:100` | 列类型 / 字符串长度 |
| `not null` | 非空约束 |
| `default:1` | 数据库默认值 |
| `uniqueIndex` / `uniqueIndex:idx_a_b` | 唯一索引 / 联合唯一索引 |
| `index` | 普通索引 |
| `comment:用户名` | 表字段注释 |
| `-` | GORM 忽略该字段（不映射到数据库） |

> `json:"-"` 和 `gorm:"-"` 互不影响：密码字段写 `json:"-"` 只是不输出给前端，GORM 仍会正常保存和查询。

## 4. 默认命名规则与自定义表名

| Go 写法 | 默认表名 / 列名 | 规则 |
| --- | --- | --- |
| `type User struct` | `users` | 蛇形复数 |
| `type UserProfile struct` | `user_profiles` | 驼峰转蛇形 + 复数 |
| `CreatedAt` / `UpdatedAt` | `created_at` / `updated_at` | 插入/更新时自动填时间 |
| `DeletedAt gorm.DeletedAt` | `deleted_at` | 启用软删除 |
| `func (User) TableName() string` | 自定义表名 | 例如 `return "t_users"` |

若希望全项目统一**单数表名**或加表前缀，在 `&gorm.Config{}` 中配置 `NamingStrategy`：

```go
// 需额外导入 "gorm.io/gorm/schema"
NamingStrategy: schema.NamingStrategy{
	TablePrefix:   "t_",  // 表名前缀：t_users
	SingularTable: true,  // 使用单数表名：t_user
},
```

## 5. 自动建表：AutoMigrate

```go
// main.go
package main

import (
	"fmt"
	"log"

	"mygorm/db"
	"mygorm/model"
)

func main() {
	dsn := "root:123456@tcp(127.0.0.1:3306)/gotest?charset=utf8mb4&parseTime=True&loc=Local"
	if err := db.Init(dsn); err != nil {
		log.Fatalf("连接数据库失败: %v", err)
	}
	if err := db.DB.AutoMigrate(&model.User{}, &model.Role{}); err != nil {
		log.Fatalf("迁移失败: %v", err)
	}
	fmt.Println("连接并迁移成功，users 表存在:", db.DB.Migrator().HasTable(&model.User{}))
}
```

运行 `go run .`，预期输出：

```text
连接并迁移成功，users 表存在: true
```

`AutoMigrate` 要点：

- 幂等：每次启动执行一次即可，会自动创建缺失的表、列和索引；
- **只增不删**：删掉结构体里的字段不会删掉数据库里的旧列；
- 修改列类型/长度时会自动 `ALTER TABLE`，生产环境重要表建议配合 SQL 迁移脚本管理。

## 6. 链式调用机制

| 方法类型 | 代表方法 | 特点 |
| --- | --- | --- |
| 链式条件方法 | `Where`、`Select`、`Omit`、`Order`、`Limit`、`Preload`、`Joins` | 只叠加条件，不发 SQL，返回 `*gorm.DB` |
| 终结方法 | `Create`、`First`、`Find`、`Update`、`Delete`、`Count`、`Scan` | 真正执行 SQL，结果写入 `.Error` 和 `.RowsAffected` |

```go
var users []model.User
err := db.DB.Where("status = ?", 1).Order("id DESC").Limit(10).Find(&users).Error
```

## 常见坑

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `Error 1049: Unknown database` | DSN 里的数据库还没创建 | 先执行 `CREATE DATABASE gotest CHARACTER SET utf8mb4` |
| `Error 1146: Table doesn't exist` | 没运行 `AutoMigrate` | 启动时调用 `db.AutoMigrate(...)` |
| 读时间字段报 `unsupported Scan` | DSN 少了 `parseTime=True` | 补上 `parseTime=True&loc=Local` |
| 存中文或 emoji 变 `???` | 字符集不是 `utf8mb4` | 库、表和 DSN 都用 `utf8mb4` |
| 密码被 API JSON 输出 | 只写了 `gorm:"-"` 没写 `json:"-"` | 给密码字段写 `json:"-"` |

## 本节小结

- 连接时顺手配好 `Logger`、`TranslateError: true` 和连接池三件套（`MaxIdleConns`/`MaxOpenConns`/`ConnMaxLifetime`）。
- 结构体字段标签分清楚 `gorm` 与 `json`；`AutoMigrate` 幂等但不自动删列。
- 链式方法拼条件，终结方法发 SQL，每次执行检查 `.Error`。
- 配套 Web 分层实践见 [4.2 接入 Gin 实战：实现 TodoRepository](../04-原生SQL与调试/02-接入Gin实战.md)。
