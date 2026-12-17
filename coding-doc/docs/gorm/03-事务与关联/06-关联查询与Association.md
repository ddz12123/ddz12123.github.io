# 3.6 Preload、Joins 与 Association

学完一对一、一对多、多对多建模后，这一节把关联查询的**选型对比（防 N+1）**、**Association API**、以及**级联创建/删除控制**一次总结到位。

## 1. 什么是 N+1 问题？

查 100 个用户和每个用户的角色，如果先查 1 次用户列表、再在 `for` 循环里给每个用户单独查角色，会产生 **1 + 100 = 101 条 SQL**——这就是 N+1。

用 `Preload` 后，不管有 10 个还是 1000 个用户，都只需要 **2 条 SQL**（`users` 一条 + `IN (...)` 批量查关联一条）。

## 2. `Preload` 常用写法大全

```go
// 1. 单层预加载（参数是结构体字段名！）
db.Preload("Roles").Find(&users)

// 2. 嵌套预加载（每多一层多 1 条 SQL）
db.Preload("Orders.Items").Find(&users)

// 3. 一次加载所有顶层关联
db.Preload(clause.Associations).Find(&users)

// 4. 带条件字符串
db.Preload("Orders", "status = ?", "paid").Find(&users)

// 5. 带自定义函数（排序、Select 裁剪敏感列）
db.Preload("Roles", func(tx *gorm.DB) *gorm.DB {
	return tx.Select("id", "name", "sort").Order("sort ASC")
}).Find(&users)
```

## 3. `Preload` vs `Joins("关联名")` vs 手写 `Joins("JOIN ...")`

```mermaid
flowchart TD
    Q["关联查询目标？"] -->|"只是按子表条件过滤主表"| RawJoin["手写 Joins('JOIN ...') + Distinct()<br/>1 条 SQL"]
    Q -->|"需要把关联字段读进结构体"| T{"关系类型？"}
    T -->|"Has One / Belongs To（单对象）"| NamedJoin["Joins('字段名')<br/>1 条 LEFT JOIN"]
    T -->|"Has Many / Many To Many（切片）"| Pre["Preload('字段名')<br/>2~3 条 IN 批量查询"]
```

| 需求 | 推荐写法 | SQL 数量 | 适用关系 |
| --- | --- | --- | --- |
| 查主表，顺带拿**一对一**或**所属父表** | `db.Joins("Profile").Find(&users)` | **1 条** LEFT JOIN | `Has One`、`Belongs To` |
| 按**一对一/父表**字段过滤主表 | `db.Joins("Profile").Where("Profile.city = ?", "上海").Find(&users)` | **1 条** LEFT JOIN | `Has One`、`Belongs To` |
| 查主表，顺带拿**一对多/多对多**切片 | `db.Preload("Orders").Find(&users)` | 2 条（嵌套再 +1） | `Has Many`、`Many To Many` |
| 按**一对多/多对多**字段过滤主表 | `db.Joins("JOIN orders ON ...").Where(...).Distinct().Find(&users)` | 1 条 JOIN | `Has Many`、`Many To Many` |

记忆口诀：**一对一/父表用 `Joins("字段名")`，一对多/多对多取列表用 `Preload("字段名")`，按子表过滤主表用手写 `Joins("JOIN ...")` + `Distinct()`。**

## 4. `Association` API 全家桶

针对**某一条已存在的主记录**（主键非 0）操作它的关联，所有方法都**直接返回 `error`**（`Count` 返回 `int64`）：

| 方法 | 作用 | 对关联表本身的影响 |
| --- | --- | --- |
| `Find(&dst)` | 只查这条记录的关联对象 | 无 |
| `Count()` | 统计关联数量 | 无 |
| `Append(&obj / &slice)` | 追加关联 | 若对象未入库可能顺带创建 |
| `Replace(&obj / &slice)` | 全量替换为新关联（删旧关系 + 建新关系） | 多对多仅删中间表；一对一/一对多会把旧记录外键置 `NULL` |
| `Delete(&obj / &slice)` | 解除指定关联关系 | 多对多仅删中间表；一对一/一对多会把外键置 `NULL` |
| `Clear()` | 清空该记录的全部关联 | 同上 |

```go
var user User
db.First(&user, 1)

// 统计角色数
count := db.Model(&user).Association("Roles").Count()

// 查询角色列表
var roles []Role
err := db.Model(&user).Association("Roles").Find(&roles)

// 追加角色（已存在的 role 对象）
err = db.Model(&user).Association("Roles").Append(&role)

// 整批替换（最常用在“编辑用户角色”接口，建议包进事务）
err = db.Transaction(func(tx *gorm.DB) error {
	return tx.Model(&user).Association("Roles").Replace(&newRoles)
})

// 解除单个关联
err = db.Model(&user).Association("Roles").Delete(&role)

// 清空全部关联
err = db.Model(&user).Association("Roles").Clear()
```

> **常见错**：把 `Association("Roles").Count()` 误以为是 `tx.Count(&n)`；以及给 `Append` / `Replace` 忘了传指针。

## 5. 级联写入与级联删除控制

| 场景 | 写法 | 说明 |
| --- | --- | --- |
| 创建/更新主表时**完全跳过**所有关联 | `db.Omit(clause.Associations).Create(&user)` | 只写 `users` 表 |
| 只绑定已有角色，**不改动** `roles` 表内容 | `db.Omit("Roles.*").Create(&user)` | 只插 `users` 和中间表 `user_roles` |
| 更新主表时连同嵌套关联的属性一起更新 | `db.Session(&gorm.Session{FullSaveAssociations: true}).Updates(&user)` | 慎用，注意范围 |
| 删除用户时**同时删掉关联记录**（应用层） | `db.Select("Profile", "Orders").Delete(&user)` | 也会触发各表的软删除 |
| 删除用户时清空所有关联 | `db.Select(clause.Associations).Delete(&user)` | 影响面较大，确认业务需要再使用 |

## 常见坑

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `unsupported relations for schema` | `Preload` 里写了表名 `roles` 或未导出的小写字段 | 改成结构体字段名 `Roles` |
| 关联数据永远为空 / `nil` | 默认懒加载关闭，不写 `Preload`/`Joins` 就不查 | 查询时显式加上 `Preload` 或 `Joins` |
| `Joins("Orders")` 报错或数据异常 | `Joins("字段名")` 不支持切片关联 | 一对多/多对多用 `Preload` |
| `Association` 操作报主键为空 | `user.ID` 为 `0` | 先查出带 `ID` 的主记录，或赋值 `user.ID` |

## 本节小结

- 远离 N+1：查列表批量预加载，不要在 `for` 循环里查关联。
- 一对一/Belongs To 首选 `Joins("字段名")`；一对多/多对多首选 `Preload("字段名")`。
- `Association` API 专门管理单条主记录的关联关系，`Replace` 是“编辑绑定”的标配。
- 写关联时用 `Omit("Roles.*")` 防止误插/误改已有的对端记录。
