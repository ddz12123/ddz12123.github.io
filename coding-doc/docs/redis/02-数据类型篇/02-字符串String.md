# 2.2 字符串 String

String 是 Redis 最基础、使用率最高的类型：一个 key 对应一个字符串值，最大 512MB。主要用途：缓存、计数器、验证码，及分布式锁的基础。

## 值的内容

- 普通文本：`"hello"`、`"张三"`
- 数字：`"100"`（本质也是字符串，Redis 能识别并对其加减）
- JSON 字符串：`'{"name":"张三","age":20}'`（缓存对象的常用方式）
- 二进制数据（如图片字节）

## 基础操作

```text
# 存 / 取 / 覆盖
127.0.0.1:6379> set nickname "小明"
OK
127.0.0.1:6379> get nickname
"小明"
127.0.0.1:6379> set nickname "大明"     # 直接覆盖
OK

# 一次存多个、取多个（m = multi）
127.0.0.1:6379> mset k1 v1 k2 v2 k3 v3
OK
127.0.0.1:6379> mget k1 k2 k3
1) "v1"
2) "v2"
3) "v3"

# 追加内容，返回追加后的长度
127.0.0.1:6379> append nickname "同学"
(integer) 12
127.0.0.1:6379> get nickname
"大明同学"

# 获取长度（字节数，一个中文占 3 字节）
127.0.0.1:6379> strlen nickname
(integer) 12
```

## 数字自增自减（计数器）

value 是整数时可直接加减：

```text
127.0.0.1:6379> set views 0
OK
127.0.0.1:6379> incr views          # +1，返回新值
(integer) 1
127.0.0.1:6379> incr views
(integer) 2
127.0.0.1:6379> incrby views 10     # +10
(integer) 12
127.0.0.1:6379> decr views          # -1
(integer) 11
127.0.0.1:6379> decrby views 5      # -5
(integer) 6
```

关键点：

1. `incr` 原子执行：并发下不丢计数。自行用“先 get，加 1，再 set”会因并发算错。
2. 对不存在的 key 执行 `incr`，按 0 处理，直接返回 1，无需初始化。

对非数字执行 `incr` 报错：

```text
127.0.0.1:6379> set name "abc"
OK
127.0.0.1:6379> incr name
(error) ERR value is not an integer or out of range
```

小数用 `incrbyfloat`：

```text
127.0.0.1:6379> set price 9.9
OK
127.0.0.1:6379> incrbyfloat price 0.6
"10.5"
```

## SET 的高级参数

```text
# EX：存的同时设置过期时间（秒）
127.0.0.1:6379> set sms:code:138xxxx8000 6666 EX 60
OK

# NX：只有 key 不存在时才能设置成功（Not eXists）
127.0.0.1:6379> set lock:order:1001 "server-A" NX
OK                       # 第一次：成功
127.0.0.1:6379> set lock:order:1001 "server-B" NX
(nil)                    # 第二次：失败，因为 key 已存在

# XX：只有 key 已存在时才设置（用于"只更新，不新建"）
127.0.0.1:6379> set notexist "v" XX
(nil)
```

`SET key value NX EX 30` 是分布式锁的基本实现：先设置成功者持有锁，30 秒后自动释放。见 4.2。

## 典型应用场景

### 缓存对象

把数据库对象转成 JSON 存入，设置过期避免永远陈旧；取出后反序列化：

```text
127.0.0.1:6379> set user:1001 '{"id":1001,"name":"张三","vip":true}' EX 3600
OK
127.0.0.1:6379> get user:1001
"{\"id\":1001,\"name\":\"张三\",\"vip\":true}"
```

### 计数器

```text
incr article:55:views          # 文章阅读量 +1
incrby account:1001:gold 100   # 账户金币 +100
```

### 手机验证码

```text
# 发送验证码时：存 5 分钟
set sms:code:13800138000 482913 EX 300

# 用户提交时：取出比对
get sms:code:13800138000

# 验证通过后：立即删除，防止重复使用
del sms:code:13800138000
```

### 限流（简易版）

限制某接口每个用户每分钟最多请求 10 次：

```text
incr rate:api:user:1001          # 每次请求 +1
expire rate:api:user:1001 60     # 第一次请求时设置 60 秒过期
# 代码里判断：返回值 > 10 则拒绝请求
```

## 小结

| 命令 | 作用 |
|------|------|
| `set` / `get` / `mset` / `mget` | 基本存取 |
| `set key value EX 秒 NX` | 带过期 + 不存在才设置 |
| `incr` / `decr` / `incrby` / `decrby` | 原子加减 |
| `append` / `strlen` | 追加 / 长度 |

String 的两大主要场景：JSON 缓存与原子计数器。