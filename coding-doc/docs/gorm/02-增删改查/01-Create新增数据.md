# 2.1 插入数据 Create 与 Upsert

`Create` 写入单条或批量记录时**必须传入指针**（`&user` / `&users`），否则数据库生成的自增主键及默认值无法回填至原变量。

## 1. 单条、批量与分批插入

```go
// 1) 单条插入
user := model.User{Username: "zhangsan", Password: "hashed_value", Nickname: "张三", Status: 1}
res := db.DB.Create(&user)
if res.Error != nil {
	return res.Error
}
fmt.Printf("ID=%d RowsAffected=%d\n", user.ID, res.RowsAffected)

// 2) 切片批量插入（合并为单条多值 INSERT）
users := []model.User{
	{Username: "lisi", Password: "p1", Nickname: "李四"},
	{Username: "wangwu", Password: "p2", Nickname: "王五"},
}
if err := db.DB.Create(&users).Error; err != nil {
	return err
}

// 3) 大批量分批插入（避免超出 MySQL max_allowed_packet 或单句参数上限）
if err := db.DB.CreateInBatches(&users, 100).Error; err != nil {
	return err
}
```

- `CreateInBatches` 默认在内部开启事务，每批 100 条全部成功才提交；若在 `gorm.Config` 配置 `CreateBatchSize: 500`，普通 `Create(&slice)` 也会自动按 500 分批。
- **PostgreSQL / SQLite 参数上限**：PG 单语句参数上限 65535，每行 10 列时批次不应超过 ~6000 行（常用 500~1000）。

## 2. 零值与 `default` 标签行为

字段声明了 `gorm:"default:1"`（如 `User.Status`）且实例赋值为 Go 零值 `Status: 0` 时，**GORM 在生成 `INSERT` 时会跳过该列**，数据库将写入默认值 `1` 而非 `0`。

四种精确处理方式：

| 方式 | 写入零值 `0`？ | 回填自增 `ID`？ | 触发 Hooks？ | 备注 |
| --- | --- | --- | --- | --- |
| `db.Select("Username", "Password", "Status").Create(&u)` | **是** | 是 | 是 | 推荐；只插入指定列 |
| `db.Omit("Status").Create(&u)` | 否（强制走 DB 默认） | 是 | 是 | 反向排除 |
| 模型字段改为指针 `*int` | **是**（`nil` 走默认，指向 `0` 写 `0`） | 是 | 是 | 最清晰的强类型表达 |
| `db.Model(&model.User{}).Create(map[string]any{...})` | **是** | **否** | 部分不触发 | 仅纯字典场景使用 |

> 存在关联字段且仅想写入主表时，加 `Omit(clause.Associations)`；仅绑定已有对端记录（如角色）时加 `Omit("Roles.*")`（见 3.5 / 3.6）。

## 3. Upsert：`clause.OnConflict` 跨方言差异

```go
import "gorm.io/gorm/clause"

user := model.User{Username: "zhangsan", Password: "p", Nickname: "张三-新"}

// 1) 冲突时更新指定列（取值来自待插入的新行 VALUES）
err := db.DB.Clauses(clause.OnConflict{
	Columns:   []clause.Column{{Name: "username"}},
	DoUpdates: clause.AssignmentColumns([]string{"nickname", "updated_at"}),
}).Create(&user).Error

// 2) 冲突时写入自定义表达式/常量（例如累加计数）
err = db.DB.Clauses(clause.OnConflict{
	Columns: []clause.Column{{Name: "username"}},
	DoUpdates: clause.Assignments(map[string]any{
		"login_count": gorm.Expr("login_count + 1"),
		"nickname":    "已更新",
	}),
}).Create(&user).Error

// 3) 冲突时静默忽略
err = db.DB.Clauses(clause.OnConflict{DoNothing: true}).Create(&user).Error
```

方言差异（重要）：
- **PostgreSQL / SQLite**：`Columns` **必须**准确对应已有唯一约束/主键列；生成 `ON CONFLICT ("username") DO UPDATE SET ...`。
- **MySQL**：生成 `INSERT INTO ... ON DUPLICATE KEY UPDATE ...`，**忽略 `Columns` 字段**，任意唯一索引冲突均触发 `DoUpdates`。
- **PostgreSQL `RETURNING`**：配合 `clause.Returning{Columns: []clause.Column{{Name: "id"}, {Name: "status"}}}` 可在单次往返拿回数据库计算列。

## 4. 唯一冲突错误处理

在 1.1 中开启 `TranslateError: true` 后，直接用标准库判断哨兵错误（跨 MySQL/PG/SQLite 一致，无需解析驱动错误码 `1062` / `23505`）：

```go
if errors.Is(err, gorm.ErrDuplicatedKey) {
	// 返回 409 Conflict
}
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `Create` 后 `user.ID` 仍为 `0` | 传值 `Create(user)` 而非指针 | 改为 `Create(&user)` |
| `default:1` 字段无法插入 `0` | 结构体零值被省略 | 用 `Select(...)` 或将字段改为 `*int` |
| `map` 插入后 `ID` / `CreatedAt` 未回填 | `map` 方式不回填自增主键 | 优先传结构体指针 |
| MySQL `OnConflict` 意外覆盖了其他唯一键冲突行 | MySQL `ON DUPLICATE KEY UPDATE` 忽略 `Columns` | 检查表上全部唯一索引语义，或改用事务内显式查改 |

## 本节小结

- 单条/批量统一传指针：`Create(&u)`、`Create(&slice)`、`CreateInBatches(&slice, 500)`。
- `default` 标签与零值冲突时用 `Select` 或指针字段；关联插入注意 `Omit("Roles.*")`。
- 幂等写入用 `clause.OnConflict`（留意 MySQL 与 PG/SQLite 的 `Columns` 语义差异）；错误判断依赖 `TranslateError: true` + `errors.Is(err, gorm.ErrDuplicatedKey)`。
