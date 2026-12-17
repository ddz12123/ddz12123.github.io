# 1.1 GORM 连接、配置、模型定义与 AutoMigrate

GORM 基于 Go `database/sql` 构建，通过结构体标签与链式 AST 生成参数化 SQL（占位符 `?` / `$1` 防注入），保留直接操作底层 `*sql.DB` 连接池与原生 SQL 的能力。

## 学习路线

```mermaid
flowchart LR
    C1["第 1 章<br/>连接 / 连接池 / 模型 / AutoMigrate"] --> C2["第 2 章<br/>Create / 查询 / 零值陷阱 / 软删除"]
    C2 --> C3["第 3 章<br/>事务 / 表关系 / Preload & Joins"]
    C3 --> C4["第 4 章<br/>原生 SQL / Hooks / 调试 / Gin 实战"]
```

## 1. 驱动安装与 DSN

```bash
mkdir mygorm && cd mygorm
go mod init mygorm
go get gorm.io/gorm
go get gorm.io/driver/mysql     # MySQL
# go get gorm.io/driver/postgres # PostgreSQL
# go get gorm.io/driver/sqlite   # SQLite（需要 CGO/gcc）
```

常用数据库 DSN：

| 数据库 | DSN 示例 | 关键参数 |
| --- | --- | --- |
| MySQL | `root:123456@tcp(127.0.0.1:3306)/gotest?charset=utf8mb4&parseTime=True&loc=Local` | `charset=utf8mb4` 完整 UTF-8；`parseTime=True` 将时间列扫描为 `time.Time`；`loc=Local` 解析时区 |
| PostgreSQL | `host=127.0.0.1 user=postgres password=123456 dbname=gotest port=5432 sslmode=disable TimeZone=Asia/Shanghai` | `sslmode=require`（云库） |
| SQLite | `test.db?_journal_mode=WAL&_busy_timeout=5000` | WAL 模式提升并发读写，`busy_timeout` 缓解写锁冲突 |

## 2. `gorm.Config` 与 `*sql.DB` 连接池

```go
// db/db.go
package db

import (
	"context"
	"log"
	"os"
	"time"

	"gorm.io/driver/mysql"
	"gorm.io/gorm"
	"gorm.io/gorm/logger"
	"gorm.io/gorm/schema"
)

var DB *gorm.DB

func Init(dsn string) error {
	newLogger := logger.New(
		log.New(os.Stdout, "\r\n", log.LstdFlags),
		logger.Config{
			SlowThreshold:             200 * time.Millisecond, // 超过阈值输出慢 SQL 告警
			LogLevel:                  logger.Info,            // 生产环境设为 logger.Warn 或 Error
			IgnoreRecordNotFoundError: true,                   // 不把 ErrRecordNotFound 当错误刷屏
			ParameterizedQueries:      false,                  // 生产可设为 true，隐藏日志中的敏感绑定参数
			Colorful:                  true,
		},
	)

	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
		Logger:         newLogger,
		TranslateError: true, // 将底层驱动错误翻译为 gorm.ErrDuplicatedKey / ErrForeignKeyViolated 等哨兵错误
		PrepareStmt:    true, // 缓存预编译语句，提升重复 SQL 执行效率（多连接注意池大小）
		NamingStrategy: schema.NamingStrategy{
			TablePrefix:   "",    // 可设全局表前缀，如 "t_"
			SingularTable: false, // true 则使用单数表名（user 而非 users）
		},
		// CreateBatchSize:                        500,  // Create(&slice) 默认分批大小
		// SkipDefaultTransaction:                 true, // 禁用单条写操作的隐式事务（性能敏感时启用）
		// DisableForeignKeyConstraintWhenMigrating: true, // 禁止 AutoMigrate 建物理外键（大型互联网常用）
	})
	if err != nil {
		return err
	}

	sqlDB, err := db.DB()
	if err != nil {
		return err
	}
	sqlDB.SetMaxIdleConns(10)                  // 空闲连接上限（一般 ≤ MaxOpenConns）
	sqlDB.SetMaxOpenConns(50)                  // 活跃+空闲总连接上限（多副本须核算 DB max_connections）
	sqlDB.SetConnMaxLifetime(time.Hour)        // 单连接最长存活时间（应小于 MySQL wait_timeout）
	sqlDB.SetConnMaxIdleTime(15 * time.Minute) // 空闲连接最长保留时间（Go 1.15+）

	// 启动即探活（fail-fast），并支持通过 sqlDB.Stats() 暴露连接池监控指标
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	if err := sqlDB.PingContext(ctx); err != nil {
		_ = sqlDB.Close()
		return err
	}

	DB = db
	return nil
}
```

- `SetConnMaxLifetime` 控制连接总寿命（防止 DNS 切换/防火墙断连/内存膨胀）；`SetConnMaxIdleTime` 回收长期空闲连接。
- `gorm.Open` 内部会先执行一次驱动校验，但加 `PingContext` 可明确控制启动探活超时。
- 服务优雅停机时（在 `http.Server.Shutdown` **之后**）调用 `sqlDB.Close()`。

## 3. 定义模型与 `gorm` 标签详解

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
	Password    string         `gorm:"size:128;not null" json:"-"` // json:"-" 仅隐藏序列化，不影响 GORM 读写
	Nickname    string         `gorm:"size:64" json:"nickname"`
	Status      int            `gorm:"not null;default:1" json:"status"`
	LoginCount  int            `gorm:"not null;default:0" json:"login_count"`
	LastLoginAt *time.Time     `json:"last_login_at"` // 允许 NULL 的时间列使用指针
	CreatedAt   time.Time      `json:"created_at"`    // 自动维护创建时间
	UpdatedAt   time.Time      `json:"updated_at"`    // 自动维护更新时间
	DeletedAt   gorm.DeletedAt `gorm:"index" json:"-"` // 存在即启用软删除
}

type Role struct {
	ID          uint   `gorm:"primaryKey" json:"id"`
	Name        string `gorm:"size:64;not null;uniqueIndex" json:"name"`
	Description string `gorm:"size:255" json:"description"`
	Sort        int    `gorm:"not null;default:0" json:"sort"`
}
```

常用 `gorm` 标签（多个用分号 `;` 分隔）：

| 标签 | 行为 |
| --- | --- |
| `primaryKey` / `autoIncrement` | 主键 / 自增（整型主键默认开启） |
| `column:user_name` | 指定数据库列名 |
| `type:varchar(100)` / `size:100` | 显式 SQL 类型 / 字符长度 |
| `not null` / `default:1` | 非空约束 / 数据库默认值（注意插入零值陷阱，见 2.1） |
| `uniqueIndex` / `uniqueIndex:idx_a_b,priority:1` | 单列唯一索引 / 联合唯一索引（`priority` 指定列序） |
| `index` / `index:idx_a_b` | 普通索引 / 联合索引 |
| `check:age > 0` | `CHECK` 约束 |
| `precision:10;scale:2` | 数值精度 |
| `serializer:json` | 自动将结构体/切片/map 序列化为 JSON 写入列 |
| `<-:create` / `<-:update` / `<-:false` / `->:false` | 字段级读写权限控制 |
| `-` | GORM 完全忽略（不读写、不迁移） |

> 默认命名规则：`User` → `users`、`UserProfile` → `user_profiles`、`CreatedAt` → `created_at`；单表覆盖实现 `func (User) TableName() string`。

## 4. `AutoMigrate` 能力与生产边界

```go
if err := db.DB.AutoMigrate(&model.User{}, &model.Role{}); err != nil {
	log.Fatalf("迁移失败: %v", err)
}
```

- 幂等创建缺失的表、列、索引与（未禁用时的）外键约束；**只增不删**，删除结构体字段不会 `DROP COLUMN`。
- **生产大表风险**：修改已有列类型/长度或新增索引会触发 `ALTER TABLE`（可能导致元数据锁或长表拷贝）。生产大表应使用版本化 SQL 迁移工具（如 `goose` / `golang-migrate` / `atlas`）在发布流水线中审查执行。

## 5. 链式方法 vs 终结方法

- **链式方法**（只拼接 `Statement` 子句，不发 SQL）：`Where`、`Select`、`Omit`、`Order`、`Limit`、`Offset`、`Preload`、`Joins`、`Scopes`、`Clauses`。
- **终结方法**（真正执行 SQL 并写入 `.Error` / `.RowsAffected`）：`Create`、`First`、`Take`、`Last`、`Find`、`Count`、`Pluck`、`Scan`、`Update`、`Updates`、`Save`、`Delete`、`Raw/Exec`。

> 每次终结调用后必须检查 `.Error`；关联写法衔接见 [4.2 接入 Gin 实战：实现 TodoRepository](../04-原生SQL与调试/02-接入Gin实战.md)。

## 常见坑

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `Error 1049: Unknown database` | DSN 指定数据库不存在 | 先执行 `CREATE DATABASE gotest CHARACTER SET utf8mb4` |
| 扫描时间列报 `unsupported Scan` | MySQL DSN 缺 `parseTime=True` | 补齐 `parseTime=True&loc=Local` |
| 密码等敏感值出现在慢 SQL 日志中 | `ParameterizedQueries: false` | 生产设为 `true` 并将 `LogLevel` 改为 `logger.Warn` |
| `json:"-"` 后 GORM 不再存密码 | 混淆了 `json` 与 `gorm` 标签 | 确认只写了 `json:"-"` 而未写 `gorm:"-"` |
| `TranslateError` 未把 1062 转为 `ErrDuplicatedKey` | 未开启 `TranslateError: true` | 在 `gorm.Config` 中开启 |

## 本节小结

- 生产连接配置齐备：`Logger`（`Warn` + `ParameterizedQueries`）、`TranslateError: true`、`SetMaxIdleConns`/`SetMaxOpenConns`/`SetConnMaxLifetime`/`SetConnMaxIdleTime` 与 `PingContext`。
- 区分 `gorm` 与 `json` 标签；`AutoMigrate` 幂等只增不删，大表变更交给版本化迁移工具。
