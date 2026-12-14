# 1.3 初识 redis-cli

`redis-cli` 是 Redis 的命令行客户端：连接服务端后按 `key-value` 方式存取数据。连接成功的提示符为 `127.0.0.1:6379>`。

## 连接

```bash
# 连接本机默认端口
redis-cli

# 完整写法：指定主机、端口、密码
redis-cli -h 127.0.0.1 -p 6379 -a yourpassword

# Docker 用户
docker exec -it my-redis redis-cli
```

```text
127.0.0.1:6379> ping
PONG
```

退出用 `quit` 或 `exit`，或 `Ctrl + C`。

## SET 与 GET

```text
127.0.0.1:6379> set name zhangsan     # 存：把 "zhangsan" 存到 key "name" 里
OK

127.0.0.1:6379> get name              # 取：读取 key "name" 的值
"zhangsan"

127.0.0.1:6379> get age               # 取一个不存在的 key
(nil)                                  # nil 表示"没有这个 key"
```

要点：

- `set` 同一个 key 会覆盖旧值。
- key 和 value 都区分大小写，`name` 与 `Name` 是两个不同的 key。
- `(nil)` 表示 key 不存在，不是报错。

## 常用基础命令

```text
# 查看所有 key（学习环境用，生产环境禁用，见下）
127.0.0.1:6379> keys *
1) "name"

# 判断 key 是否存在（1 存在，0 不存在）
127.0.0.1:6379> exists name
(integer) 1

# 删除 key（返回删除的个数）
127.0.0.1:6379> del name
(integer) 1

# 再取就没有了
127.0.0.1:6379> get name
(nil)

# 查看 key 存的是什么类型
127.0.0.1:6379> set greeting hello
OK
127.0.0.1:6379> type greeting
string
```

生产环境禁用 `keys *`：它遍历所有 key，Redis 单线程执行期间其他请求会被阻塞，线上可能引发事故。工作中用 `scan` 代替（附录速查表有）。

## 16 个逻辑数据库

Redis 默认自带 16 个逻辑数据库，编号 0~15，默认使用 0 号，彼此隔离。

```text
127.0.0.1:6379> select 1        # 切换到 1 号库
OK
127.0.0.1:6379[1]> get greeting  # 提示符出现 [1]，1 号库里没有这个 key
(nil)
127.0.0.1:6379[1]> select 0     # 切回 0 号库
OK
127.0.0.1:6379> get greeting
"hello"
```

```text
dbsize        # 当前库有多少个 key
flushdb       # 清空当前库（危险）
flushall      # 清空所有 16 个库（更危险）
```

实际工作中很少用多数据库（集群模式只支持 0 号库），不同业务靠 key 前缀区分（见 2.1）。

## 实用技巧

### 帮助命令

```text
127.0.0.1:6379> help set

  SET key value [NX | XX] [GET] [EX seconds | PX milliseconds ...]
  summary: Set the string value of a key
  since: 1.0.0
```

按类型浏览：`help @string`、`help @list`、`help @hash` 等。

### 不进入交互模式直接执行命令

```bash
redis-cli set name zhangsan
redis-cli get name
```

适合写脚本时使用。

### 中文乱码

`get` 返回 `\xe4\xb8\xad...` 转义时，连接加 `--raw`：

```bash
redis-cli --raw
```

### 查看服务器信息

```text
127.0.0.1:6379> info server      # 版本、运行时间等
127.0.0.1:6379> info memory      # 内存使用情况
```

## 小结

| 命令 | 作用 |
|------|------|
| `set key value` | 存 |
| `get key` | 取 |
| `del key` | 删 |
| `exists key` | 是否存在 |
| `type key` | 查看类型 |
| `keys *` | 列出所有 key（仅限学习环境） |
| `select n` | 切换数据库 |
| `help 命令名` | 查看命令帮助 |