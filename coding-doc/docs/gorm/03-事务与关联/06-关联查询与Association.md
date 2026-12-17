# 3.6 Preload、Joins、InnerJoins 与 Association

本节总结 GORM 关联加载的**选型与 SQL 行为差异**、`Association` API 返回值约定，以及**级联写入/删除边界**。

## 1. N+1 成因与 `Preload` 用法

逐行遍历 `users` 并在循环内查询每个用户的 `roles` 会发出 `1 + N` 条 SQL。`Preload` 将子表查询合并为一条 `WHERE fk IN (...)` 批量查询：

```go
// 1. 单层预加载（参数是 Go 结构体字段名，非表名）
db.Preload("Roles").Find(&users)

// 2. 嵌套预加载（每多一层 +1 条 SQL）
db.Preload("Orders.Items").Find(&users)

// 3. 预加载全部顶层关联
db.Preload(clause.Associations).Find(&users)

// 4. 条件字符串（仅过滤子切片，不过滤主表！）
db.Preload("Orders", "status = ?", "paid").Find(&users)

// 5. 回调定制（裁剪列、排序；禁止在回调中用 Limit 实现“每组 Top N”）
db.Preload("Roles", func(tx *gorm.DB) *gorm.DB {
	return tx.Select("id", "name", "sort").Order("sort ASC")
}).Find(&users)
```

## 2. `Preload` vs `Joins("字段名")` vs `InnerJoins("字段名")` vs 手写 `Joins("JOIN ...")`

```mermaid
flowchart TD
    Q["关联查询需求？"] -->|"仅按子表条件过滤主表"| RawJoin["手写 Joins('JOIN ...') + Distinct()<br/>1 条 SQL"]
    Q -->|"需将关联数据填充进结构体"| T{"关系类型？"}
    T -->|"Has One / Belongs To（单对象）"| NamedJoin["Joins('字段名') LEFT JOIN<br/>或 InnerJoins('字段名') INNER JOIN"]
    T -->|"Has Many / Many To Many（切片）"| Pre["Preload('字段名')<br/>2~3 条 IN 批量 SQL"]
```

| 需求 | 推荐方法 | SQL 形态与条数 | 备注 |
| --- | --- | --- | --- |
| 查主表 + **一对一 / 所属父表**（允许无子行） | `db.Joins("Profile").Find(&users)` | 1 条 `LEFT JOIN` | PG 下别名加双引号 `"Profile"."city"`，MySQL 下 `` `Profile`.`city` `` |
| 查主表 + **一对一 / 所属父表**（仅保留有匹配项） | `db.InnerJoins("Profile").Find(&users)` | 1 条 `INNER JOIN` | GORM v1.25+；支持嵌套及过滤回调 `InnerJoins("Profile", db.Where(...))` |
| 查主表 + **一对多 / 多对多切片** | `db.Preload("Orders").Find(&users)` | 2 条（嵌套再 +1） | 支持主表分页不失真 |
| 按**一对多 / 多对多**字段筛选主表 | `db.Joins("JOIN orders ON ...").Where(...).Distinct().Find(&users)` | 1 条 `JOIN` | **必加 `Distinct()`** 防主表重复 |

## 3. `Association` API 与返回值差异

对**主键非零**的主记录管理关联关系（注意 `Find` 与其余方法的返回值区别）：

| 方法 | 返回值类型 | 对关联表行本身的影响 |
| --- | --- | --- |
| `Find(&dst)` | `error` | 只读查询 |
| `Count()` | `int64`（错误查 `.Association(...).Error`） | 只读计数 |
| `Append(&obj / &slice)` | `error` | 未入库对象可能触发 `INSERT` |
| `Replace(&obj / &slice)` | `error` | 多对多仅更新中间表；一对一/一对多将旧行外键置 `NULL`（**外键 `NOT NULL` 会报错！**） |
| `Delete(&obj / &slice)` | `error` | 同上（解除关系） |
| `Clear()` | `error` | 同上（解除全部关系） |
| `Unscoped().Clear()` | `error` | 强制物理删除中间表行（即使中间表含 `DeletedAt`） |

```go
var user model.User
db.First(&user, 1)

count := db.Model(&user).Association("Roles").Count()
if err := db.Model(&user).Association("Roles").Error; err != nil {
	return err
}

var roles []model.Role
if err := db.Model(&user).Association("Roles").Find(&roles); err != nil {
	return err
}

// 整批替换建议包裹事务，确保删旧建新原子性
err := db.Transaction(func(tx *gorm.DB) error {
	return tx.Model(&user).Association("Roles").Replace(&newRoles)
})
```

## 4. 级联写入与级联删除控制矩阵

| 场景 | 写法 | 实际效果 |
| --- | --- | --- |
| 创建/更新主表时完全忽略所有关联 | `db.Omit(clause.Associations).Create(&user)` | 仅写入 `users` |
| 创建主表并绑定**已有**角色（不插入/更新 `roles`） | `db.Omit("Roles.*").Create(&user)` | 仅插 `users` 与中间表 `user_roles` |
| 保存主表及关联对象全部字段更新 | `db.Session(&gorm.Session{FullSaveAssociations: true}).Updates(&user)` | 慎用，易覆盖对端已有记录 |
| 应用层删除主表同时删除子表（支持软删除） | `db.Select("Profile", "Orders").Delete(&user)` | 依次触发对应表的软删/物理删 |
| 删除主表并关联清空所有子表 | `db.Select(clause.Associations).Delete(&user)` | 影响面极大，务必核对业务范围 |
| 数据库物理级联 `OnDelete:CASCADE` | 模型外键标签 `constraint:OnDelete:CASCADE` | **仅物理 `DELETE` 触发**，软删除不触发 |

## 常见坑

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `unsupported relations for schema` | `Preload` 误传表名 `"roles"` 或小写字段 | 改为结构体导出字段名 `"Roles"` |
| `Joins("Orders")` 报错或数据错位 | `Joins("字段名")` 不支持切片关联 | 一对多/多对多用 `Preload` |
| `Preload` 回调 `Limit(2)` 后仅第一个用户有数据 | `Limit` 作用于全局 `IN (...)` 子查询 | 每组 Top-N 须用窗口函数 `ROW_NUMBER()` 原生 SQL |
| `Replace` 一对一/一对多报外键非空错 | 旧行外键为 `NOT NULL`，默认置 `NULL` | 改在事务内显式更新或先删旧再建新 |
| `Association` 操作报主键为空 | `user.ID == 0` | 先查出或显式赋值 `user.ID` |

## 本节小结

- 一对一/Belongs To 用 `Joins("字段")` 或 `InnerJoins("字段")`；一对多/多对多取列表用 `Preload("字段")`；按子表筛选主表用手写 `JOIN` + `Distinct()`。
- 关联写操作常用 `Omit("Roles.*")` 避免误改已有对端表；`Association` 批替换包入 `db.Transaction`。
- 数据库 `OnDelete:CASCADE` 不对软删除生效，软删级联需应用层 `Select("...").Delete(&u)`。
