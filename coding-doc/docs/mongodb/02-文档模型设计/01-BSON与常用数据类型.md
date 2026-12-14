# 2.1 BSON 与常用数据类型

MongoDB 实际存储格式是 BSON（JSON 的二进制扩展），支持 ObjectId、日期、二进制、Decimal128 等 JSON 没有的类型。

## 常用类型

| BSON 类型 | 示例 | 说明 |
| --- | --- | --- |
| String | `"张三"` | 字符串 |
| Number | `18` / `18.5` | 整数与浮点 |
| Boolean | `true` | 布尔值 |
| Date | `new Date()` | 日期时间 |
| Array | `["go", "mongodb"]` | 数组 |
| Object | `{ city: "杭州" }` | 嵌套对象 |
| ObjectId | `ObjectId("...")` | 常用作 `_id` |
| null | `null` | 空值 |

```javascript
db.users.insertOne({
  username: "zhangsan",
  age: 18,
  active: true,
  tags: ["vip", "new"],
  profile: {
    city: "杭州",
    bio: "后端开发"
  },
  createdAt: new Date()
})
```

## ObjectId 与类型严格性

`_id` 为 ObjectId 时，查询值必须是 ObjectId 类型，字符串形式查不到：

```javascript
db.users.findOne({ _id: ObjectId("665f0e0b6f8c2b5f8e123456") })   // 正确
db.users.findOne({ _id: "665f0e0b6f8c2b5f8e123456" })            // 类型不同，通常无结果
```

## 日期

插入当前时间用 `new Date()`，按时间范围查询用 `$gte` 等操作符配 `ISODate(...)`：

```javascript
db.users.insertOne({
  username: "lisi",
  createdAt: new Date()
})

db.users.find({
  createdAt: { $gte: ISODate("2026-01-01T00:00:00Z") }
})
```

后端通常以 UTC 存储时间，展示时再按用户时区格式化。

## 数组查询

字段值为数组时，直接以元素值匹配即命中包含该元素的文档：

```javascript
db.posts.insertOne({
  title: "MongoDB 入门",
  tags: ["mongodb", "database", "backend"]
})

db.posts.find({ tags: "mongodb" })
```

## 嵌套字段查询

嵌套路径用点号字符串：

```javascript
db.users.insertOne({
  username: "zhaoliu",
  profile: { city: "上海", company: "example" }
})

db.users.find({ "profile.city": "上海" })
```

字段名本身不要包含点号，否则路径会被解析为嵌套层级，查询与更新变复杂。

## 金额表示

金额不要用浮点数保存（精度问题）。两种做法：按最小单位存整数（`priceCent: 19900` 表示 199 元），或用 Decimal128。

## 注意事项

- ObjectId 与其字符串形式不可混用查询，见上。
- 时间字段存 Date 类型而非字符串，否则范围查询、排序不可靠（字符串格式还须统一）。
