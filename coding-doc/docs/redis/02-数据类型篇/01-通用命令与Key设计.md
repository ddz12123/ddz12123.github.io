# 2.1 通用命令与 Key 设计

通用命令操作 key 本身，不关心 value 的类型，适用于所有数据类型。

## 通用命令

### 增删查

```text
127.0.0.1:6379> set article:1 "hello"
OK

# 是否存在
127.0.0.1:6379> exists article:1
(integer) 1

# 删除（可以一次删多个，返回实际删除的个数）
127.0.0.1:6379> del article:1 article:2
(integer) 1

# 查看类型
127.0.0.1:6379> type article:1
string
```

### 重命名

```text
127.0.0.1:6379> set oldname "data"
OK
127.0.0.1:6379> rename oldname newname
OK
```

### 过期时间

key 到期自动删除，是缓存场景的基础。

```text
# 设置 key 10 秒后过期
127.0.0.1:6379> set code 8888
OK
127.0.0.1:6379> expire code 10
(integer) 1

# 查看还剩几秒（TTL = Time To Live）
127.0.0.1:6379> ttl code
(integer) 7

# 10 秒后再看
127.0.0.1:6379> ttl code
(integer) -2        # -2 表示 key 已经不存在了
127.0.0.1:6379> get code
(nil)
```

| `ttl` 返回值 | 含义 |
|--------|------|
| 正整数 | 剩余存活秒数 |
| `-1` | key 存在，但永不过期（默认状态） |
| `-2` | key 不存在（可能已过期被删，也可能从未存在过） |

相关命令：

```text
pexpire key 5000    # 以毫秒为单位设置过期
persist key         # 移除过期时间，变为永久
set code 8888 EX 60 # set 时直接带上过期时间（推荐写法，原子操作）
```

绝大多数缓存 key 都应设置过期时间；永久 key 累积会占满内存。

### 遍历 key：SCAN 而非 KEYS

`keys *` 会遍历全部 key 并阻塞 Redis。`scan` 每次只返回一小批，分多次遍历：

```text
# 从游标 0 开始，匹配 user:* 的 key，每批约 100 个
127.0.0.1:6379> scan 0 match user:* count 100
1) "0"           # 返回的新游标，为 0 表示遍历结束
2) 1) "user:1:name"
   2) "user:2:name"
```

用法：拿返回的游标继续 `scan <游标>`，直到游标为 0。生产环境用 `scan`。

## Key 命名规范

Redis 的 key 平铺在一起、没有表结构，命名需统一。业界通用格式：

```text
业务名:对象名:ID:属性
```

```text
shop:user:1:name        → 商城系统，用户1的名字
shop:user:1:profile     → 商城系统，用户1的资料
shop:product:100:stock  → 商城系统，商品100的库存
blog:article:55:views   → 博客系统，文章55的阅读量
```

好处：含义明确、不同对象 ID 不冲突（如 `user:1` 与 `product:1`）、可按前缀批量查找（如 `scan 0 match shop:user:*`）；RedisInsight 等工具会按冒号显示为层级树。

其他建议：

- key 不超过 100 字符，兼顾内存与可读性（如 `u:1:n` 过短）。
- 只用小写字母、数字、冒号、下划线、点。
- 统一风格并写入团队文档。

## 小结

- 通用命令：`exists` / `del` / `type` / `rename` / `expire` / `ttl` / `persist` / `scan`
- `ttl` 返回 `-1` 是永不过期，`-2` 是不存在。
- 缓存 key 尽量都设置过期时间。
- key 命名用 `业务:对象:ID:属性` 格式。