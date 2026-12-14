# 2.3 哈希 Hash

Hash 在一个 key 中保存多个 field → value 对：每个字段独立读写，适合需要单独改字段的对象，如购物车。

| | String + JSON | Hash |
|---|---|---|
| 存储形式 | 整个对象序列化成一个字符串 | 每个字段独立存储 |
| 改一个字段 | 取出整个 JSON → 反序列化 → 改 → 序列化 → 存回 | 一条命令直接改（`hset`） |
| 读一个字段 | 必须取出整个 JSON | 可以只取需要的字段（`hget`） |
| 适合场景 | 整存整取、字段不常单独改 | 字段经常单独读写（如库存、积分） |

## 基础操作

Hash 命令都以 `h` 开头：

```text
# 存字段（可以一次存多个）
127.0.0.1:6379> hset user:1001 name "张三" age 20 city "北京"
(integer) 3

# 取单个字段
127.0.0.1:6379> hget user:1001 name
"张三"

# 取多个字段
127.0.0.1:6379> hmget user:1001 name age
1) "张三"
2) "20"

# 取全部字段（字段名和值交替返回）
127.0.0.1:6379> hgetall user:1001
1) "name"
2) "张三"
3) "age"
4) "20"
5) "city"
6) "北京"

# 修改就是再 hset 一次（覆盖）
127.0.0.1:6379> hset user:1001 city "上海"
(integer) 0        # 返回 0 表示字段已存在、是覆盖；1 表示新建了字段
```

## 常用命令

```text
# 删除字段
127.0.0.1:6379> hdel user:1001 city
(integer) 1

# 判断字段是否存在
127.0.0.1:6379> hexists user:1001 name
(integer) 1

# 字段数量
127.0.0.1:6379> hlen user:1001
(integer) 2

# 只取所有字段名 / 只取所有值
127.0.0.1:6379> hkeys user:1001
1) "name"
2) "age"
127.0.0.1:6379> hvals user:1001
1) "张三"
2) "20"

# 字段值自增（和 String 的 incrby 一样是原子的）
127.0.0.1:6379> hincrby user:1001 age 1
(integer) 21
```

过期时间只能设置在整个 key 上（`expire user:1001 3600`），不能给单个 field 设置过期（Redis 7.4 之后才支持 field 级过期）。

## 典型应用场景

### 存储对象：购物车

`field` 是商品 ID，`value` 是数量：

```text
# 用户 1001 的购物车
127.0.0.1:6379> hset cart:1001 product:100 2 product:205 1
(integer) 2

# 商品 100 数量 +1
127.0.0.1:6379> hincrby cart:1001 product:100 1
(integer) 3

# 删除某个商品
127.0.0.1:6379> hdel cart:1001 product:205
(integer) 1

# 查看整个购物车
127.0.0.1:6379> hgetall cart:1001
1) "product:100"
2) "3"

# 购物车商品种类数
127.0.0.1:6379> hlen cart:1001
(integer) 1
```

### 统计一组相关计数

一篇文章的多个维度计数放在一个 key 里：

```text
hincrby article:55:stats views 1     # 阅读 +1
hincrby article:55:stats likes 1     # 点赞 +1
hincrby article:55:stats shares 1    # 分享 +1
hgetall article:55:stats             # 一次取出全部统计
```

## String + JSON 与 Hash 的选择

- 整存整取、不改单个字段 → String + JSON（缓存商品详情）
- 字段频繁单独读写、需要原子增减 → Hash（购物车、账户余额、统计）
- 对象嵌套很深（对象里有数组和对象）→ String + JSON（Hash 的 value 只能是字符串）

## 小结

| 命令 | 作用 |
|------|------|
| `hset key field value [field value ...]` | 存字段 |
| `hget` / `hmget` / `hgetall` | 取字段 |
| `hdel` / `hexists` / `hlen` | 删 / 判断 / 计数 |
| `hkeys` / `hvals` | 所有字段名 / 所有值 |
| `hincrby` | 字段原子加减 |

Hash 的定位：需要单独读写字段的对象，典型是购物车。