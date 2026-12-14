# 4.1 原生 SQL、错误处理与调试

## 原生 SQL：Raw 与 Exec

链式方法覆盖不到的场景（复杂统计、数据库特有语法）可退回原生 SQL：

```go
// Raw + Scan：查询
type Res struct {
    Username string
    RoleCnt  int64
}
var res Res
db.DB.Raw("SELECT username, COUNT(ur.role_id) AS role_cnt FROM users u "+
    "LEFT JOIN user_roles ur ON ur.user_id = u.id WHERE u.id = ? GROUP BY username",
    1).Scan(&res)

// Exec：执行写语句
db.DB.Exec("UPDATE users SET status = ? WHERE id = ?", 1, 10)

// Raw 也可以接链式方法
db.DB.Raw("SELECT * FROM users WHERE status = ?", 1).Scan(&users)
```

`?` 占位符照常使用。`Raw` 里的表名不会自动加软删除条件 `deleted_at IS NULL`，需要时自己写。

## 错误处理

```go
err := db.DB.First(&user, 1).Error

// 记录不存在：errors.Is 判断，不要比对字符串
if errors.Is(err, gorm.ErrRecordNotFound) { ... }

// 没命中任何行的更新/删除：不是 error，看影响行数
result := db.DB.Where("status = ?", 9).Delete(&model.User{})
result.RowsAffected // 0
```

常见错误：

| 错误 | 触发场景 |
|------|------|
| `gorm.ErrRecordNotFound` | First/Take/Last 没查到 |
| `gorm.ErrMissingWhereClause` | 不带条件的全局 Update/Delete（安全保护） |
| `gorm.ErrDuplicatedKey` | 唯一键冲突（需全局配置 `TranslateError: true` 才会翻译成该错误） |
| `gorm.ErrInvalidData` | dest 不是指针/结构体/切片等支持的类型 |

## Hooks：模型生命周期钩子

增删改查前后会触发钩子，注册时「没填昵称就用用户名」是典型用法：

| 操作 | 触发顺序 |
|------|------|
| Create | BeforeSave → BeforeCreate → （SQL）→ AfterCreate → AfterSave |
| Update | BeforeSave → BeforeUpdate → （SQL）→ AfterUpdate → AfterSave |
| Delete | BeforeDelete → （SQL）→ AfterDelete |
| Query | AfterFind |

```go
func (u *User) BeforeCreate(tx *gorm.DB) error {
    if u.Nickname == "" {
        u.Nickname = u.Username
    }
    return nil // 返回 error 会中断操作并回滚
}
```

钩子把逻辑藏进模型，调用方看不到。只放这个模型自己的规则（默认值、校验），业务流程别塞进来。

## Scope：可复用的查询片段

同一条件多处使用时封装成 Scope（固定签名的函数）：

```go
// 无参数的 scope
func Enabled(db *gorm.DB) *gorm.DB {
    return db.Where("status = ?", 1)
}

// 带参数的 scope：返回闭包
func Paginate(page, size int) func(db *gorm.DB) *gorm.DB {
    return func(db *gorm.DB) *gorm.DB {
        return db.Offset((page - 1) * size).Limit(size)
    }
}

// 使用：Scopes 依次串联
db.DB.Scopes(Enabled, Paginate(1, 10)).Find(&users)
// WHERE status = 1 LIMIT 10 OFFSET 0
```

2.3 的分页逻辑用 `Paginate` 封装后，所有列表接口可复用一份。

## 调试

### Debug：打印本次 SQL

```go
db.DB.Debug().Where("status = ?", 1).Find(&users)
// 控制台输出 SQL 模板、参数和耗时（默认 Info 级别本就打印每条 SQL）
```

### DryRun：只生成不执行

```go
stmt := db.DB.Session(&gorm.Session{DryRun: true}).
    Where("status = ?", 1).Find(&users)

fmt.Println(stmt.Statement.SQL.String()) // SELECT * FROM `users` WHERE status = ? AND `users`.`deleted_at` IS NULL（软删除条件自动生成）
fmt.Println(stmt.Statement.Vars)         // [1]
```

### ToSQL：直接拿完整 SQL

```go
sql := db.DB.ToSQL(func(tx *gorm.DB) *gorm.DB {
    return tx.Model(&model.User{}).Where("status = ?", 1).Limit(10).Find(&users)
})
fmt.Println(sql) // 参数已填好的可执行 SQL
```

`Session` 还能做单次会话的其他配置（选项名与 `gorm.Open` 的 `&gorm.Config{}` 相同）：

| 常用选项 | 作用 |
|------|------|
| `DryRun` | 生成 SQL 不执行 |
| `PrepareStmt` | 预编译语句缓存，提速 |
| `SkipDefaultTransaction` | 关闭单操作默认事务 |
| `AllowGlobalUpdate` | 允许无条件的全局更新/删除（危险） |
| `CreateBatchSize` | 批量插入自动分批大小 |
| `Logger` | 本次会话的日志级别 |

## 速查表

```go
// 插入
DB.Create(&u); DB.Create(&list); DB.CreateInBatches(&list, 100)

// 查询
DB.First(&u, id)                       // 主键一条（无记录报错）
DB.Find(&list, ids)                    // 主键多条
DB.Where("col = ?", v).First(&u)       // 条件一条
DB.Where("col IN ?", slice).Find(&list)
DB.Model(&T{}).Count(&n)               // 计数
DB.Model(&T{}).Pluck("id", &ids)       // 抽单列
DB.Select("a,b").Order("id DESC").Limit(10).Offset(0).Find(&list) // 排序分页
DB.Select("...").Group("g").Having("...").Scan(&rows)             // 聚合

// 更新
DB.Model(&u).Update("col", v)                      // 单字段
DB.Model(&u).Updates(map[string]interface{}{...})  // 多字段（含零值）
DB.Model(&u).Select("col1","col2").Updates(T{...}) // struct 强制含零值
DB.Model(&u).Update("col", gorm.Expr("col + ?", 1))// 数据库表达式

// 删除
DB.Delete(&u); DB.Delete(&T{}, ids); DB.Unscoped().Delete(&u) // 物理删

// 事务
DB.Transaction(func(tx *gorm.DB) error { ...; return nil })

// 关联
DB.Preload("Roles").Find(&list)
DB.Model(&u).Association("Roles").Replace(&roles)
DB.Table("t").Joins("JOIN t2 ON ...").Where(...).Scan(&rows)

// 调试
DB.Debug(); DB.Session(&gorm.Session{DryRun: true}); DB.ToSQL(fn)
```

## 注意事项

| 现象 | 原因 | 解决 |
|------|------|------|
| `Raw` 查出已删除的数据 | 原生 SQL 不自动加 `deleted_at IS NULL` | SQL 里手动写软删条件 |
| 钩子没执行 | 方法定义在值接收者上，或名字拼错 | 用指针接收者 `func (u *User) BeforeCreate(tx *gorm.DB) error` |
| 全表被更新却没报错 | 用了 `AllowGlobalUpdate` | 生产环境别开这个开关 |
| 生产环境满屏 SQL 日志 | 默认 Info 级别打印每条 SQL | 配置 `logger.Default.LogMode(logger.Warn)` |
