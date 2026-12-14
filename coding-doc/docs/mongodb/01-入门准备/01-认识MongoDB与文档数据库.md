# 1.1 认识 MongoDB 与文档数据库

MongoDB 是文档数据库：数据以类 JSON 的文档存储，不用关系型的固定表结构。一条用户文档示例：

```javascript
{
  _id: ObjectId("665f0e0b6f8c2b5f8e123456"),
  username: "zhangsan",
  email: "zhangsan@example.com",
  age: 18,
  tags: ["vip", "new"],
  profile: {
    city: "杭州",
    bio: "后端开发"
  },
  createdAt: new Date()
}
```

文档可包含字符串、数字、布尔、数组、嵌套对象、日期与 ObjectId，嵌套结构直接写入同一文档。

## 层级与概念对照

```text
MongoDB 实例
└── database 数据库
    └── collection 集合
        └── document 文档
```

| MongoDB | MySQL 类比 | 说明 |
| --- | --- | --- |
| database | database | 数据库 |
| collection | table | 同类文档的容器 |
| document | row | 一条数据 |
| field | column | 文档中的一个键值 |
| `_id` | primary key | 文档唯一标识 |
| BSON | — | 实际存储格式，JSON 的二进制扩展，见 2.1 |

## 集合内文档可以结构不同

MySQL 表要求每行字段齐同；MongoDB 同一集合的文档字段可不完全相同：

```javascript
{ username: "zhangsan", age: 18 }
{ username: "lisi", email: "lisi@example.com" }
```

灵活性不等于随意：字段命名、必填字段、索引、文档体积上限、内嵌或引用，均需在建模时定好，由后端代码约束（见 2.2、2.3）。

## 适用场景

适合：结构变化较快的业务、文档型数据（文章、商品、日志、配置）、嵌套结构数据、需要水平扩展的读写场景。

不适合：强依赖复杂 JOIN、强关系约束、财务级强一致事务的业务，这类场景用关系型数据库更常见。

## 注意事项

- 「不用建表、随便存」是误解：MongoDB 没有建表步骤，但文档结构设计仍然必要。
- 结构灵活意味着数据质量靠应用层保证，无统一字段时查询、排序与统计都会出问题。
