# 4.1 原生 SQL、错误处理与调试

链式 API 覆盖不了的复杂报表、窗口函数或数据库特有语法，可以退回原生 SQL；同时掌握 `WithContext`、Hooks、Scopes 和调试三板斧（`Debug` / `DryRun` / `ToSQL`）。

## 1. 原生 SQL：`Raw` 与 `Exec`

```go
// Raw + Scan：执行 SELECT 查询
type UserRoleStat struct {
	Username string `gorm:"column:username"`
	RoleCnt  int64  `gorm:"column:role_cnt"`
}
var stats []UserRoleStat
err := db.DB.Raw(`
	SELECT u.username, COUNT(ur.role_id) AS role_cnt
	FROM users u
	LEFT JOIN user_roles ur ON ur.user_id = u.id
	WHERE u.deleted_at IS NULL AND u.status = ?
	GROUP BY u.id, u.username
`, 1).Scan(&stats).Error

// Exec：执行 INSERT / UPDATE / DELETE / DDL
res := db.DB.Exec("UPDATE users SET status = ? WHERE id = ?", 1, 10)
if res.Error != nil {
	return res.Error
}
fmt.Println("影响行数:", res.RowsAffected)
```

> **重要提醒**：`Raw` 和 `Exec` **不会**自动追加软删除条件 `deleted_at IS NULL`，必须自己写进 SQL 里；同时仍然必须用 `?` 占位符传参防注入。

## 2. 传递请求上下文：`WithContext(ctx)`

在 Gin 等 Web 服务里，应该把 `c.Request.Context()` 传给 GORM，这样客户端断开或请求超时时能及时取消慢查询：

```go
err := db.DB.WithContext(c.Request.Context()).First(&user, id).Error
```

## 3. 常见错误处理速查

```go
err := db.DB.First(&user, id).Error
switch {
case errors.Is(err, gorm.ErrRecordNotFound):
	// 记录不存在（回 404）
case errors.Is(err, gorm.ErrDuplicatedKey):
	// 唯一键冲突（需开启 TranslateError: true，回 409）
case err != nil:
	// 其他数据库错误（记日志，回 500）
}
```

| 错误常量 | 触发条件 |
| --- | --- |
| `gorm.ErrRecordNotFound` | `First` / `Take` / `Last` 没查到记录 |
| `gorm.ErrMissingWhereClause` | 不带 `WHERE` 条件的全局更新或删除 |
| `gorm.ErrDuplicatedKey` | 唯一键冲突（需 `gorm.Config{TranslateError: true}`） |
| `gorm.ErrInvalidData` | 目标参数不是指针或不支持的类型 |

## 4. Hooks：模型生命周期钩子

按顺序自动触发（例如插入前自动填默认昵称）：

- Create：`BeforeSave → BeforeCreate → SQL → AfterCreate → AfterSave`
- Update：`BeforeSave → BeforeUpdate → SQL → AfterUpdate → AfterSave`
- Delete：`BeforeDelete → SQL → AfterDelete`
- Query：`AfterFind`

```go
// 必须使用指针接收者！
func (u *User) BeforeCreate(tx *gorm.DB) error {
	if u.Nickname == "" {
		u.Nickname = u.Username
	}
	return nil // 返回 error 会中断操作并回滚当前事务
}
```

只把模型自身的纯规则（默认字段、简单格式规整）放进 Hook；发通知、调外部服务等业务编排不要塞进去。

## 5. Scopes：复用查询条件

```go
func ActiveUsers(db *gorm.DB) *gorm.DB {
	return db.Where("status = ?", 1)
}

func Paginate(page, size int) func(db *gorm.DB) *gorm.DB {
	return func(db *gorm.DB) *gorm.DB {
		if page < 1 {
			page = 1
		}
		if size < 1 || size > 100 {
			size = 10
		}
		return db.Offset((page - 1) * size).Limit(size)
	}
}

var users []model.User
db.DB.Scopes(ActiveUsers, Paginate(1, 10)).Order("id DESC").Find(&users)
```

## 6. 调试三板斧：`Debug` / `DryRun` / `ToSQL`

```go
// 1. Debug：打印这一次查询的 SQL、参数与耗时
db.DB.Debug().Where("status = ?", 1).Find(&users)

// 2. DryRun：只生成 SQL，不真正发到数据库
stmt := db.DB.Session(&gorm.Session{DryRun: true}).Where("status = ?", 1).Find(&users)
fmt.Println(stmt.Statement.SQL.String())
fmt.Println(stmt.Statement.Vars)

// 3. ToSQL：直接拿到参数已填充好的 SQL 字符串（用于排查或日志）
sqlStr := db.DB.ToSQL(func(tx *gorm.DB) *gorm.DB {
	return tx.Model(&model.User{}).Where("status = ?", 1).Limit(10).Find(&users)
})
fmt.Println(sqlStr)
```

常用 `gorm.Session` 选项：`DryRun`、`PrepareStmt`（预编译缓存）、`SkipDefaultTransaction`、`AllowGlobalUpdate`、`CreateBatchSize`、`Logger`、`FullSaveAssociations`。

## 7. 高频 API 速查表

```go
// 新增
db.Create(&u); db.Create(&list); db.CreateInBatches(&list, 100)

// 查询
db.First(&u, id)                                       // 查一条（无记录报错）
db.Find(&list, ids)                                    // 查列表
db.Where("col = ?", v).Find(&list)                     // 占位符防注入
db.Select("a, b").Order("id DESC").Limit(10).Offset(0).Find(&list)
db.Model(&T{}).Count(&n); db.Model(&T{}).Pluck("id", &ids)

// 更新 / 删除
db.Model(&u).Updates(map[string]any{"col": 0})         // 含零值更新
db.Model(&u).Update("cnt", gorm.Expr("cnt + ?", 1))    // 原子更新
db.Delete(&u); db.Unscoped().Delete(&u)                // 软删 / 物理删

// 事务
db.Transaction(func(tx *gorm.DB) error { return nil })

// 关联
db.Joins("Profile").First(&u, id)                      // 一对一 / Belongs To
db.Preload("Orders.Items").First(&u, id)               // 一对多 / 嵌套
db.Omit("Roles.*").Create(&u)                          // 绑定已有角色不误插
db.Model(&u).Association("Roles").Replace(&roles)      // 全量替换关联
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `Raw` 查出了已软删除的记录 | 原生 SQL 不自动加软删条件 | 手动加上 `deleted_at IS NULL` |
| `BeforeCreate` 钩子没触发 | 方法接收者写成了值类型 `(u User)` | 改为指针接收者 `(u *User)` |
| 生产环境 SQL 日志刷屏 | 日志级别为 `logger.Info` | 生产环境改为 `logger.Warn` |
| 唯一键冲突没匹配到 `ErrDuplicatedKey` | 没开启错误翻译 | 连接时加 `TranslateError: true` |

## 本节小结

- 复杂 SQL 用 `Raw` / `Exec` + `?` 占位符，并手动补软删条件。
- 接口里养成 `WithContext(c.Request.Context())` 传上下文的习惯。
- 复用查询条件用 `Scopes`；排查 SQL 用 `Debug()` / `DryRun` / `ToSQL`。
