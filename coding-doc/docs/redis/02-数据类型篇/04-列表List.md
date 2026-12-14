# 2.4 列表 List

List 是有序、可重复的字符串列表，两端都能插入和弹出，可用于队列、栈和最新 N 条列表。

- 有序：按插入顺序保存（不是按大小排序）
- 可重复：同一值可出现多次
- 两端都可以 push / pop，可模拟队列和栈

## 基础操作

List 命令以 `l`（left）或 `r`（right）开头：

```text
# 从左边压入（注意：多个元素时是逐个从左塞入）
127.0.0.1:6379> lpush mylist a b c
(integer) 3
# 过程：[a] → [b,a] → [c,b,a]，所以现在列表是 c,b,a
左(L)  ←→  [ c, b, a ]  ←→  右(R)

# 从右边压入
127.0.0.1:6379> rpush mylist x
(integer) 4
# 现在是 [c, b, a, x]

# 查看范围（0 是第一个，-1 是最后一个，lrange key 0 -1 = 查看全部）
127.0.0.1:6379> lrange mylist 0 -1
1) "c"
2) "b"
3) "a"
4) "x"

# 从左弹出 / 从右弹出（取出并删除）
127.0.0.1:6379> lpop mylist
"c"
127.0.0.1:6379> rpop mylist
"x"

# 长度
127.0.0.1:6379> llen mylist
(integer) 2

# 按下标取单个元素（不删除）
127.0.0.1:6379> lindex mylist 0
"b"
```

`lrange` 下标支持负数：`-1` 是最后一个、`-2` 是倒数第二个，与 Python 切片相同。

## 实现队列和栈

```text
队列（先进先出 FIFO）：lpush + rpop     （左边进，右边出）
栈  （后进先出 LIFO）：lpush + lpop     （左边进，左边出）
```

队列示例：

```text
127.0.0.1:6379> lpush queue 任务1
(integer) 1
127.0.0.1:6379> lpush queue 任务2
(integer) 2
127.0.0.1:6379> rpop queue
"任务1"              # 先进来的先出去
127.0.0.1:6379> rpop queue
"任务2"
```

## 阻塞弹出：BLPOP / BRPOP

队列为空时反复 `rpop` 是轮询，浪费资源。阻塞版 pop 在队列为空时等待，直到有新元素或超时：

```text
# 等待 queue 出现元素，最多等 30 秒（0 表示无限等待）
127.0.0.1:6379> brpop queue 30
（此处会卡住...直到另一个客户端 lpush queue 新任务）
1) "queue"
2) "新任务"
```

可开两个 redis-cli 窗口验证：一个执行 `brpop queue 0` 等待，另一个 `lpush queue hello`，第一个窗口立刻收到数据——这是最简单的生产者-消费者模型。

## 其他实用命令

```text
# 只保留指定范围，其余删除（做"最新 N 条"的关键）
127.0.0.1:6379> ltrim mylist 0 99      # 只留前 100 个

# 删除值等于 x 的元素：count>0 从左删 count 个，<0 从右删，=0 删所有
127.0.0.1:6379> lrem mylist 1 "b"

# 修改指定下标的值
127.0.0.1:6379> lset mylist 0 "newvalue"
```

## 典型应用场景

### 最新动态列表

新内容从左边进，只保留最新 100 条：

```text
lpush user:1001:feed "动态ID:9527"
ltrim user:1001:feed 0 99            # 修剪，防止无限增长
lrange user:1001:feed 0 9            # 取最新 10 条展示
```

### 简易任务队列

```text
# 生产者（Web 服务）：用户下单后把任务扔进队列
lpush task:send_email '{"to":"a@b.com","subject":"订单确认"}'

# 消费者（后台进程）：阻塞式取任务处理
brpop task:send_email 0
```

List 做队列没有 ack 确认机制：消费者取走任务后崩溃，任务会丢失。可靠性要求高时用 Redis Stream 或专业消息队列（RabbitMQ / Kafka）。

## 小结

| 命令 | 作用 |
|------|------|
| `lpush` / `rpush` | 左 / 右压入 |
| `lpop` / `rpop` | 左 / 右弹出 |
| `blpop` / `brpop` | 阻塞式弹出（做队列用） |
| `lrange key 0 -1` | 查看全部元素 |
| `ltrim` | 只保留指定范围 |
| `llen` / `lindex` / `lrem` | 长度 / 按下标取 / 删除指定值 |

两个公式：`lpush + rpop` = 队列，`lpush + lpop` = 栈。