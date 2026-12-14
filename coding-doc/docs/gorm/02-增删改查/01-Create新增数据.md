# 2.1 插入数据：Create

用 `Create` 向 `users` 表写入数据。

## 插入一条记录

```go
user := model.User{
    Username: "zhangsan",
    Password: "$2a$10$xxxx", // 假设是加密后的密码
    Nickname: "小三",
    Status:   1,
}

result := db.DB.Create(&user)
// INSERT INTO `users` (`username`,`password`,`nickname`,`status`,`created_at`,`updated_at`)
// VALUES ('zhangsan','$2a$10$xxxx','小三',1,'2026-01-01 12:00:00','2026-01-01 12:00:00')

result.Error        // 错误信息，nil 表示成功
result.RowsAffected // 影响行数，插入成功是 1
user.ID             // 自增主键已回填，例如 1
```

要点：

- **必须传指针** `Create(&user)`，传值时 GORM 无法回填自增 ID；
- `CreatedAt`/`UpdatedAt` 不用手动赋值，GORM 自动填当前时间；
- 带 `default` 标签的字段取零值时不出现在 INSERT 中，走数据库默认值（本教程 `Status` 标了 `default:1`）；无 `default` 标签的字段零值照常写入。

## 批量插入

切片直接传入生成**一条**多值 INSERT：

```go
users := []model.User{
    {Username: "lisi", Status: 1},
    {Username: "wangwu", Status: 1},
    {Username: "zhaoliu", Status: 1},
}
db.DB.Create(&users)
// INSERT INTO `users` (`username`,`status`,...) VALUES ('lisi',1,...),('wangwu',1,...),('zhaoliu',1,...)

for i := range users {
    fmt.Println(users[i].ID) // 每条的 ID 都已回填
}
```

数据量大时用 `CreateInBatches` 分批写入，避免单条 SQL 过大：

```go
db.DB.CreateInBatches(&users, 100) // 每批 100 条
```

## 控制写入的字段

默认写所有非零值字段，可用 `Select` / `Omit` 控制：

```go
// 只写这两个字段，其余列用数据库默认值
db.DB.Select("Username", "Password").Create(&user)

// 除 Nickname 之外都写
db.DB.Omit("Nickname").Create(&user)
```

需要显式写入零值时（如带 `default:1` 的 `status` 要存 0），用 `Select` 指定字段即可写入。

## Upsert：存在则更新

`username` 有唯一索引，重复插入报 `Error 1062: Duplicate entry`。实现「不存在则插入、存在则更新该列」用 `clause.OnConflict`：

```go
import "gorm.io/gorm/clause"

db.DB.Clauses(clause.OnConflict{
    Columns:   []clause.Column{{Name: "username"}},            // 冲突判定列
    DoUpdates: clause.AssignmentColumns([]string{"nickname"}), // 冲突时更新哪些列
}).Create(&user)
// INSERT INTO `users` (...) VALUES (...)
// ON DUPLICATE KEY UPDATE `nickname`=VALUES(`nickname`)
```

## 写法速查

| 需求 | 写法 |
|------|------|
| 插入后拿到自增 ID | 传指针，读 `user.ID` |
| 插入一批 | `Create(&slice)`，一条 SQL |
| 大批量导入 | `CreateInBatches(&slice, 100)` |
| 某字段写零值 | `Select` 指定字段 |
| 不写某字段 | `Omit` 或不赋值 |
| 重复插入不报错、改更新 | `clause.OnConflict` |

## 注意事项

| 现象 | 原因 | 解决 |
|------|------|------|
| `user.ID` 插入后还是 0 | 传了值 `Create(user)` 而非指针 | 用 `Create(&user)` |
| 带 default 标签的字段想存 0 没存进去 | 该字段取零值时被省略，走库默认值 | 用 `Select` 显式指定（无 default 标签字段零值本就会写库） |
| 报 `Error 1062: Duplicate entry` | 唯一索引列冲突 | 用 Upsert，或插入前先查重 |
| 循环逐条 `Create` 导入慢 | 每条一次网络往返 | 改传切片批量插入 |
