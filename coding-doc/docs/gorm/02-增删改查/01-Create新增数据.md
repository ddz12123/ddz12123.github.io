# 2.1 插入数据 Create

使用 `Create` 插入单条或批量记录，必须传**指针**，否则 GORM 无法把数据库生成的自增 `ID` 回填到结构体里。

## 1. 插入单条与读取结果

```go
user := model.User{
	Username: "zhangsan",
	Password: "$2a$10$hashedpassword",
	Nickname: "张三",
	Status:   1,
}

result := db.DB.Create(&user)
if result.Error != nil {
	return result.Error
}
fmt.Printf("新用户 ID=%d, 影响行数=%d\n", user.ID, result.RowsAffected)
```

生成的 SQL（`CreatedAt`、`UpdatedAt` 由 GORM 自动填充）：

```sql
INSERT INTO `users` (`username`,`password`,`nickname`,`status`,`login_count`,`last_login_at`,`created_at`,`updated_at`,`deleted_at`)
VALUES ('zhangsan','$2a$10$hashedpassword','张三',1,0,NULL,'2026-12-14 14:20:00','2026-12-14 14:20:00',NULL)
```

预期输出：

```text
新用户 ID=1, 影响行数=1
```

## 2. 批量插入与分批插入

传入切片会合并成**一条**多值 `INSERT`，比循环逐条 `Create` 快很多：

```go
users := []model.User{
	{Username: "lisi", Password: "p1", Nickname: "李四"},
	{Username: "wangwu", Password: "p2", Nickname: "王五"},
	{Username: "zhaoliu", Password: "p3", Nickname: "赵六"},
}

if err := db.DB.Create(&users).Error; err != nil {
	return err
}
for _, u := range users {
	fmt.Printf("username=%s id=%d status=%d\n", u.Username, u.ID, u.Status)
}
```

预期输出（每条的 `ID` 和数据库默认值 `Status=1` 均已回填）：

```text
username=lisi id=2 status=1
username=wangwu id=3 status=1
username=zhaoliu id=4 status=1
```

数据量上万条时，用 `CreateInBatches` 分批写入，避免单条 SQL 超过数据库包大小上限：

```go
err := db.DB.CreateInBatches(&users, 100).Error // 每批 100 条
```

## 3. 零值与 `default` 标签陷阱

`User.Status` 定义了 `gorm:"default:1"`。插入时如果 `Status: 0`（Go 的 `int` 零值），**GORM 默认会省略该列**，最终存进数据库的是 `1` 而不是 `0`！

三种处理方式：

```go
// 方式 1：用 Select 显式包含该列（会按真实值 0 写入）
user := model.User{Username: "disabled_user", Password: "p", Status: 0}
db.DB.Select("Username", "Password", "Status").Create(&user)

// 方式 2：用 map 插入（保留所有零值，但不会自动回填自增 ID 和钩子）
db.DB.Model(&model.User{}).Create(map[string]any{
	"username": "disabled_user2",
	"password": "p",
	"status":   0,
})

// 方式 3：模型定义时把该字段改成指针 *int，nil 走默认值，指向 0 则写 0
```

同理，可用 `Omit` 排除不想写入的字段：

```go
db.DB.Omit("Nickname").Create(&user)
```

## 4. Upsert：存在则更新（或忽略）

当 `username` 建了唯一索引时，重复插入会触发 `Error 1062: Duplicate entry`。用 `clause.OnConflict` 处理：

```go
import "gorm.io/gorm/clause"

user := model.User{Username: "zhangsan", Password: "p", Nickname: "张三-新"}

// 1. 冲突时更新指定列
err := db.DB.Clauses(clause.OnConflict{
	Columns:   []clause.Column{{Name: "username"}},
	DoUpdates: clause.AssignmentColumns([]string{"nickname", "updated_at"}),
}).Create(&user).Error

// 2. 冲突时什么都不做（不报错）
err = db.DB.Clauses(clause.OnConflict{
	DoNothing: true,
}).Create(&user).Error
```

MySQL 生成的 SQL：

```sql
INSERT INTO `users` (...) VALUES (...)
ON DUPLICATE KEY UPDATE `nickname`=VALUES(`nickname`),`updated_at`=VALUES(`updated_at`)
```

> 说明：如果在 1.1 中开启了 `TranslateError: true`，普通 `Create` 遇唯一键冲突时可以用 `errors.Is(err, gorm.ErrDuplicatedKey)` 直接判断，不用再去匹配 MySQL 错误码 `1062`。

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `Create` 后 `user.ID` 仍是 `0` | 传了值 `Create(user)` | 传指针 `Create(&user)` |
| 带 `default:1` 的字段想存 `0` 结果成了 `1` | 零值字段被省略，走数据库默认值 | 用 `Select` 显式指定，或模型字段改为 `*int` |
| 用 `map` 插入后发现 `CreatedAt` 或 `ID` 没回填 | `map` 不会自动回填主键且不触发部分模型钩子 | 优先使用结构体指针 |
| 循环里逐条 `Create` 很慢 | 每次一条网络往返 | 改成 `Create(&slice)` 或 `CreateInBatches` |

## 本节小结

- 单条和批量插入都传指针：`Create(&u)`、`Create(&slice)`、`CreateInBatches(&slice, 100)`。
- 有 `default` 标签时零值会被跳过，需写入零值用 `Select` 或指针字段。
- 冲突更新/忽略用 `clause.OnConflict`；普通冲突报错配合 `TranslateError: true` 用 `errors.Is(err, gorm.ErrDuplicatedKey)`。
