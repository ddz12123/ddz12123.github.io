# 3.3 事务与 Lua 脚本

Redis 提供两种把多条命令打包执行、执行期间不被其他客户端插入的方式：事务（MULTI/EXEC）与 Lua 脚本。两者语义与 MySQL 事务不同。

## 事务的基本用法

`multi` 开启事务 → 排队命令 → `exec` 执行：

```
127.0.0.1:6379> multi
OK
127.0.0.1:6379(TX)> set account:A 80
QUEUED                                  # 注意：命令没有执行，只是入队
127.0.0.1:6379(TX)> set account:B 120
QUEUED
127.0.0.1:6379(TX)> exec                # 一次性按顺序执行队列里的所有命令
1) OK
2) OK
```

要点：

- `multi` 之后的命令不会立即执行，而是进入队列（返回 `QUEUED`）；
- `exec` 时一次性顺序执行，执行期间不插入其他客户端的命令；
- 放弃执行用 `discard`，清空队列。

## 事务不保证原子性

MySQL 事务出错会整体回滚，Redis 不会，分两种情况。

### 入队时报错（语法错误）：整个事务不执行

```
127.0.0.1:6379> multi
OK
127.0.0.1:6379(TX)> set k1 v1
QUEUED
127.0.0.1:6379(TX)> hello-world          # 不存在的命令
(error) ERR unknown command
127.0.0.1:6379(TX)> exec
(error) EXECABORT Transaction discarded because of previous errors.
# k1 没有被设置 —— 全部作废
```

### 执行时报错（运行时错误）：出错的跳过，其余照常执行，不回滚

```
127.0.0.1:6379> multi
OK
127.0.0.1:6379(TX)> set k1 v1
QUEUED
127.0.0.1:6379(TX)> incr k1              # 对字符串 incr，执行时才会报错
QUEUED
127.0.0.1:6379(TX)> set k2 v2
QUEUED
127.0.0.1:6379(TX)> exec
1) OK
2) (error) ERR value is not an integer or out of range
3) OK                                     # k2 依然设置成功了，没有回滚
```

结论：Redis 事务保证隔离性（执行期间不被插队），但运行时错误不回滚，不保证严格原子性。官方的观点是：命令用法正确就不会出现运行时错误，回滚机制没必要且影响性能。

## WATCH：乐观锁

`watch` 可以监视 key，如果在 `exec` 之前这个 key 被**别的客户端改了**，事务就取消（`exec` 返回 nil）：

```
127.0.0.1:6379> watch stock          # 监视库存
OK
127.0.0.1:6379> multi
OK
127.0.0.1:6379(TX)> decr stock
QUEUED
127.0.0.1:6379(TX)> exec
(nil)      # ← 如果期间有人改过 stock，返回 nil，事务没执行，需要重试
```

先不加锁，提交时发现被改过就放弃重来。实际开发中更常用 Lua 脚本。

## Lua 脚本：原子执行一段逻辑

Redis 内嵌 Lua 解释器，可把一段逻辑（含 if 判断）作为脚本发给 Redis，整个脚本作为一条命令原子执行。事务做不到这一点：事务不能根据前一条命令的结果决定后一条做什么，Lua 可以。

### 基本用法

```
# eval 脚本 key个数 key... 参数...
127.0.0.1:6379> eval "return 'hello lua'" 0
"hello lua"

# 带 key 和参数：KEYS[1] 是第一个 key，ARGV[1] 是第一个参数
127.0.0.1:6379> eval "return redis.call('set', KEYS[1], ARGV[1])" 1 name lua-value
OK
127.0.0.1:6379> get name
"lua-value"
```

### 库存扣减（防超卖）

需求：库存够就扣，不够返回失败。"判断 + 扣减"必须原子，否则高并发下会超卖：

```lua
-- 脚本逻辑
local stock = tonumber(redis.call('get', KEYS[1]))
if stock and stock >= tonumber(ARGV[1]) then
    return redis.call('decrby', KEYS[1], ARGV[1])
else
    return -1
end
```

在 redis-cli 里执行（压成一行）：

```
127.0.0.1:6379> set stock 10
OK
127.0.0.1:6379> eval "local s = tonumber(redis.call('get', KEYS[1])) if s and s >= tonumber(ARGV[1]) then return redis.call('decrby', KEYS[1], ARGV[1]) else return -1 end" 1 stock 3
(integer) 7          # 扣减成功，剩 7

127.0.0.1:6379> eval "local s = tonumber(redis.call('get', KEYS[1])) if s and s >= tonumber(ARGV[1]) then return redis.call('decrby', KEYS[1], ARGV[1]) else return -1 end" 1 stock 100
(integer) -1         # 库存不足，拒绝
```

脚本执行期间 Redis 的请求依次排队，因此并发执行也不会超卖。

注意：脚本执行期间会阻塞整个 Redis，脚本必须短小，禁止在脚本里循环处理大量数据。分布式锁的"安全释放锁"、限流器等都可用 Lua 实现，套用上面的模板即可。

## 事务与 Lua 的选择

| | 事务 MULTI/EXEC | Lua 脚本 |
|---|---|---|
| 原子性 | 弱（运行时错误不回滚） | 强（整体一条命令） |
| 能否有条件逻辑（if） | 不能 | 能 |
| 实战使用频率 | 低 | 高 |

结论：需要打包多条命令时优先用 Lua 脚本；事务主要作为概念理解。

## 小结

命令一览：

| 命令 | 作用 |
|------|------|
| `multi` | 开启事务，之后的命令只入队不执行（回显 `QUEUED`） |
| `exec` | 一次性顺序执行队列里的所有命令，期间不被其他客户端插队 |
| `discard` | 放弃事务，清空命令队列 |
| `watch key` | 乐观锁：`exec` 前该 key 被别的客户端改过，事务自动取消（`exec` 返回 nil） |
| `eval 脚本 numkeys key... arg...` | 原子执行 Lua 脚本，`KEYS[n]` 取 key、`ARGV[n]` 取参数 |

- Redis 事务只保证执行期间不被插队，运行时错误不回滚。
- 需要原子地打包"判断 + 操作"时用 Lua 脚本。
