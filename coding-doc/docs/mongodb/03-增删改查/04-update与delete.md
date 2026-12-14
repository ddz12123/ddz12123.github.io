# 3.4 update 与 delete

修改用 `updateOne`/`updateMany`，第一个参数为查询条件、第二个为更新操作；删除用 `deleteOne`/`deleteMany`，参数为查询条件。

## $set 设置字段

```javascript
db.users.updateOne(
  { username: "zhangsan" },
  { $set: { age: 20, updatedAt: new Date() } }
)
```

字段不存在时 `$set` 直接创建该字段。

## $inc 数字递增

```javascript
db.posts.updateOne(
  { title: "MongoDB 入门" },
  { $inc: { "stats.views": 1 } }
)
```

适用于浏览量、点赞数等计数，单文档原子更新（见 4.3）。

## 数组更新

```javascript
// $addToSet：加入元素，已存在则不重复
db.posts.updateOne(
  { title: "MongoDB 入门" },
  { $addToSet: { tags: "backend" } }
)

// $push：允许重复
db.posts.updateOne(
  { title: "MongoDB 入门" },
  { $push: { tags: "backend" } }
)
```

## 批量更新

```javascript
db.users.updateMany(
  { status: "pending" },
  { $set: { status: "active", updatedAt: new Date() } }
)
```

执行前先用相同条件 `find` 确认命中范围：`db.users.find({ status: "pending" })`。

## 删除

```javascript
db.users.deleteOne({ username: "wangwu" })
db.users.deleteMany({ status: "disabled" })
```

**禁止无条件批量删除**：`deleteMany({})` 会清空整个集合。批量删除前先 `find` 核对命中数量。

## 软删除

业务删除优先标记：设 `deletedAt` 为当前时间，查询时统一过滤 `deletedAt: null`，便于恢复与审计：

```javascript
db.posts.updateOne(
  { _id: ObjectId("665f0e0b6f8c2b5f8e123456") },
  { $set: { deletedAt: new Date(), updatedAt: new Date() } }
)

db.posts.find({ deletedAt: null })
```
