# 3.1 insertOne 与 insertMany

新增使用 `insertOne`（单条）与 `insertMany`（批量）。

## 新增单条

```javascript
use mongodb_tutorial

db.users.insertOne({
  username: "zhangsan",
  email: "zhangsan@example.com",
  age: 18,
  status: "active",
  createdAt: new Date()
})
```

返回 `{ acknowledged: true, insertedId: ObjectId("...") }`，`insertedId` 即新文档 `_id`。

## 新增多条

```javascript
db.users.insertMany([
  {
    username: "lisi",
    email: "lisi@example.com",
    age: 20,
    status: "active",
    createdAt: new Date()
  },
  {
    username: "wangwu",
    email: "wangwu@example.com",
    age: 25,
    status: "disabled",
    createdAt: new Date()
  }
])
```

## 指定 _id

不指定时自动生成 ObjectId。需要时可显式指定任意唯一值：

```javascript
db.users.insertOne({
  _id: "user_1001",
  username: "custom_id_user"
})
```

`_id` 重复插入报 duplicate key 错误（唯一索引冲突）。

## 插入嵌套文档

子对象与数组可直接写入同一文档：

```javascript
db.posts.insertOne({
  title: "MongoDB 入门",
  content: "文档数据库基础",
  author: {
    id: ObjectId("665f0e0b6f8c2b5f8e123456"),
    username: "zhangsan"
  },
  tags: ["mongodb", "database"],
  stats: {
    views: 0,
    likes: 0
  },
  createdAt: new Date()
})
```

## 注意事项

- 字段命名全项目统一（小驼峰），见 2.2。
- 时间字段用 `new Date()` 存 Date 类型，不要存格式化字符串，否则排序与范围查询不可靠。
- 经常按 `email` 查询的字段应预先建唯一索引（见 4.1），否则先有重复数据后补唯一索引会失败：
  `db.users.createIndex({ email: 1 }, { unique: true })`。
