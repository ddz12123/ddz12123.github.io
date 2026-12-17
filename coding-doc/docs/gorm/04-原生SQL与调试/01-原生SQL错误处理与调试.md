# 4.1 原生 SQL、上下文取消、Hooks、Scopes 与调试

当链式 API 无法表达复杂报表、窗口函数或数据库特定语法时，使用 `Raw` / `Exec`；本节同时梳理 `WithContext`、错误哨兵、Hooks 事务语义、`Scopes` 与调试工具。

## 1. 原生 SQL：`Raw` 与 `Exec`

```go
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

res := db.DB.Exec("UPDATE users SET status = ? WHERE id = ?", 1, 10)
if res.Error != nil {
	return res.Error
}
fmt.Println("RowsAffected:", res.RowsAffected)
```

- `Raw` / `Exec` **不自动附加软删除条件**（`deleted_at IS NULL`）且**不触发 Hooks**；仍必须使用 `?` 参数占位符防注入。
- 需要逐行读取底层结果集时用 `rows, err := db.Raw(...).Rows()`（务必 `defer rows.Close()`）。

## 2. 请求上下文 `WithContext(ctx)` 与 `PrepareStmt`

```go
ctx, cancel := context.WithTimeout(c.Request.Context(), 2*time.Second)
defer cancel()
err := db.DB.WithContext(ctx).First(&user, id).Error
```

- `WithContext(ctx)` 克隆一个新的 `*gorm.DB` 会话并绑定 `ctx`，客户端断开或超时时驱动会取消在途 SQL。
- 全局或单会话启用预编译缓存：`db.Session(&gorm.Session{PrepareStmt: true})`，可降低重复模板 SQL 的解析成本；注意 DDL 表结构变更后可能触发 `cached plan must not change result type`（PG），此时需重启或重置缓存。

## 3. 标准错误哨兵与处理

```go
err := db.DB.WithContext(ctx).First(&user, id).Error
switch {
case errors.Is(err, gorm.ErrRecordNotFound):
	// HTTP 404
case errors.Is(err, gorm.ErrDuplicatedKey):
	// HTTP 409（需开启 TranslateError: true）
case errors.Is(err, gorm.ErrForeignKeyViolated):
	// 外键引用不存在或被引用无法删除（需开启 TranslateError: true）
case errors.Is(err, context.DeadlineExceeded), errors.Is(err, context.Canceled):
	// 请求超时或客户端断开
case err != nil:
	// HTTP 500（记录原始错误，返回脱敏信息）
}
```

其他常用哨兵：`gorm.ErrMissingWhereClause`、`gorm.ErrCheckConstraintViolated`、`gorm.ErrInvalidTransaction`、`gorm.ErrInvalidData`、`gorm.ErrInvalidField`。

## 4. Hooks（模型生命周期钩子）与事务语义

触发顺序：
- **Create**：`BeforeSave → BeforeCreate → SQL INSERT → AfterCreate → AfterSave`
- **Update**：`BeforeSave → BeforeUpdate → SQL UPDATE → AfterUpdate → AfterSave`
- **Delete**：`BeforeDelete → SQL DELETE/软删UPDATE → AfterDelete`
- **Query**：`AfterFind`

```go
// 必须为指针接收者，否则钩子不会触发！
func (u *User) BeforeCreate(tx *gorm.DB) error {
	if u.Nickname == "" {
		u.Nickname = u.Username
	}
	return nil // 返回 error 自动回滚当前事务
}
```

关键规则：
- GORM 默认将单次写操作及其 Hooks 包裹在同一个事务中（除非配置 `SkipDefaultTransaction: true`）；**钩子内若需读写数据库，必须使用传入的 `tx`，禁止引用全局 `db.DB`**。
- **跳过 Hooks 的路径**：`UpdateColumn` / `UpdateColumns`、`Raw` / `Exec`、未指定模型对象的 `Table(...)` 操作；单次操作显式跳过可用 `db.Session(&gorm.Session{SkipHooks: true})`。
- **职责边界**：Hook 仅放纯模型内不变量（默认值规整、简单校验），禁止在 Hook 内调用外部 HTTP/消息队列。

## 5. `Scopes`：可复用查询片段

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

> `Scopes` 必须基于传入的 `db` 参数链式返回新 `*gorm.DB`，避免闭包内捕获并修改外部共享切片/变量造成并发竞态。

## 6. 调试三板斧：`Debug` / `DryRun` / `ToSQL`

```go
// 1. Debug：仅对本次链式调用将 Logger 提升为 Info，输出 SQL、耗时与行数
db.DB.Debug().Where("status = ?", 1).Find(&users)

// 2. DryRun：构造 SQL 与参数但不发送给数据库
stmt := db.DB.Session(&gorm.Session{DryRun: true}).Where("status = ?", 1).Find(&users)
fmt.Println(stmt.Statement.SQL.String(), stmt.Statement.Vars)

// 3. ToSQL：返回已内联填充参数的可读 SQL（仅限日志/排查，禁止直接执行该字符串！）
sqlStr := db.DB.ToSQL(func(tx *gorm.DB) *gorm.DB {
	return tx.Model(&model.User{}).Where("status = ?", 1).Limit(10).Find(&users)
})
fmt.Println(sqlStr)
```

## 7. `sql.Null*` vs 指针列

处理可空数据库列（如 `last_login_at`、`email`）时，推荐优先使用 Go 指针（`*time.Time`、`*string`）：JSON 序列化自然映射为 `null` 而非 `{"String":"","Valid":false}`；仅在与现有 `database/sql` 代码对接时使用 `sql.NullString` / `sql.NullTime`。

## 8. 高频 API 速查

```go
// 新增
db.Create(&u); db.Create(&list); db.CreateInBatches(&list, 500)
// 查询
db.First(&u, id); db.Find(&list, ids); db.Where("col = ?", v).Find(&list)
db.Model(&T{}).Count(&n); db.Model(&T{}).Pluck("id", &ids)
// 更新 / 删除
db.Model(&u).Updates(map[string]any{"col": 0})
db.Model(&u).Update("cnt", gorm.Expr("cnt + ?", 1))
db.Delete(&u); db.Unscoped().Delete(&u)
// 事务 / 关联
db.Transaction(func(tx *gorm.DB) error { return nil })
db.Joins("Profile").First(&u, id)
db.Preload("Orders.Items").First(&u, id)
db.Omit("Roles.*").Create(&u)
db.Model(&u).Association("Roles").Replace(&roles)
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `Raw` 查询包含已软删记录 | 原生 SQL 不注入 `deleted_at IS NULL` | 手动写入 `WHERE deleted_at IS NULL` |
| `BeforeCreate` 未执行 | 接收者写成值类型 `(u User)` 或用了 `Raw`/`SkipHooks` | 改为指针接收者 `(u *User)` |
| 钩子内执行查询死锁或未随外层回滚 | 钩子内使用了全局 `db.DB` | 改为使用参数 `tx` |
| 唯一冲突未匹配 `gorm.ErrDuplicatedKey` | 未配置 `TranslateError: true` | 在 `gorm.Open` 时开启 `TranslateError: true` |
| 把 `ToSQL` 输出直接喂给 `Exec` | `ToSQL` 仅作日志展示，存在转义差异风险 | 始终使用带 `?` 的参数化 API |

## 本节小结

- 原生 SQL 用 `Raw`/`Exec` + `?` 占位符并手动处理软删条件；所有 Web 查询均应传 `WithContext(ctx)`。
- 哨兵错误依赖 `TranslateError: true`；Hooks 必用指针接收者且仅用 `tx`。
- 查询复用用 `Scopes`；SQL 排查用 `Debug()` / `DryRun` / `ToSQL`。
