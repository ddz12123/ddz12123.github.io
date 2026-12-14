# 3.2 find 与 findOne 查询

查询使用 `findOne`（取一条）与 `find`（取多条，返回游标）。

## 基本查询

```javascript
db.users.findOne({ username: "zhangsan" })   // 多条命中时只返回第一条
db.users.find({ status: "active" })
db.users.find()                              // 全部，大集合慎用（见注意事项）
db.users.find().pretty()                     // 格式化输出，便于阅读长文档
```

## 按 _id 查询

`_id` 为 ObjectId 时必须用 ObjectId 值，字符串形式查不到（原因见 2.1）：

```javascript
db.users.findOne({ _id: ObjectId("665f0e0b6f8c2b5f8e123456") })
```

## 嵌套与数组字段

点号路径查嵌套字段；数组字段直接以元素值匹配是否包含：

```javascript
db.users.find({ "profile.city": "杭州" })
db.posts.find({ tags: "mongodb" })
```

## 投影：只返回部分字段

`find` 第二个参数为投影。默认返回 `_id`，加 `_id: 0` 排除：

```javascript
db.users.find(
  { status: "active" },
  { username: 1, email: 1 }
)

db.users.find(
  { status: "active" },
  { _id: 0, username: 1, email: 1 }
)
```

复杂条件、排序、分页与排除式投影见 3.3。

## 注意事项

- 无条件 `find()` 扫全集合：数据量大时慢且占内存，列表接口应带过滤、排序与分页（3.3）。
- 查询条件中的 ObjectId、Date 等类型须与文档中实际类型一致，字符串与 ObjectId 混用是最常见的查不到原因。
