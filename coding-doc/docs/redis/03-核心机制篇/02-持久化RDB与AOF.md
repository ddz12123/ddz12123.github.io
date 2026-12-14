# 3.2 持久化：RDB 与 AOF

Redis 靠 RDB 与 AOF 两种持久化机制把内存数据写入硬盘：RDB 定时生成全量快照，AOF 记录每条写命令。

## RDB（Redis Database）：快照

RDB 把某一时刻内存中的全部数据生成二进制快照文件（默认 `dump.rdb`）保存到磁盘。

自动触发——配置文件里的 save 规则（Redis 7 默认值）：

```conf
save 3600 1      # 3600 秒内至少 1 个 key 变化，就做快照
save 300 100     # 300 秒内至少 100 个 key 变化
save 60 10000    # 60 秒内至少 10000 个 key 变化
```

手动触发：

```text
127.0.0.1:6379> bgsave      # 后台异步生成快照（推荐）
Background saving started

127.0.0.1:6379> save        # 前台同步生成，会阻塞所有请求（生产禁用）
```

`bgsave` 不阻塞的原理：Redis **fork 出子进程**写快照文件，父进程继续处理请求。子进程通过写时复制（Copy-On-Write）看到 fork 那一瞬间的内存视图，快照一致；主进程几乎不受影响。

| 优点 | 缺点 |
|------|------|
| 文件紧凑，适合备份、灾难恢复 | 两次快照之间的数据会丢失 |
| 恢复速度快（直接加载二进制） | fork 大内存实例时有短暂开销 |

## AOF（Append Only File）：写命令日志

AOF 把每条写命令追加记录到日志文件，重启时重放命令恢复数据。默认关闭，手动开启：

```conf
appendonly yes
```

### 刷盘策略：appendfsync

命令先写入内存缓冲区，何时真正落盘由 `appendfsync` 决定：

| 策略 | 行为 | 数据安全性 | 性能 |
|------|------|-----------|------|
| `always` | 每条命令都立刻刷盘 | 最多丢 1 条命令 | 慢 |
| `everysec`（默认） | 每秒刷一次盘 | 最多丢 1 秒数据 | 快 |
| `no` | 交给操作系统决定（约 30 秒） | 可能丢较多 | 最快 |

`everysec` 是绝大多数场景的平衡点：性能几乎无损，最坏丢 1 秒数据。

### AOF 重写

同一 key 多次 `set`，日志逐条保留，只有最后一条有效，文件会膨胀。AOF 重写由子进程根据当前内存数据生成等价的最简命令集，替换旧日志：

```text
127.0.0.1:6379> bgrewriteaof     # 手动触发重写
```

自动触发（默认配置）：

```conf
auto-aof-rewrite-percentage 100   # 文件比上次重写后大了 100%
auto-aof-rewrite-min-size 64mb    # 且至少达到 64MB
```

| 优点 | 缺点 |
|------|------|
| 数据安全性高（最多丢 1 秒） | 文件比 RDB 大 |
| 日志可读、可修复 | 恢复比 RDB 慢（要重放命令） |

## 混合持久化（Redis 4.0+）

```conf
aof-use-rdb-preamble yes    # Redis 7 默认开启
```

原理：AOF 重写时，先把全量数据以 RDB 格式写入 AOF 文件开头，之后的增量命令以 AOF 格式追加。恢复时先加载 RDB 部分，再重放少量增量命令：恢复快且丢数据少。

## 配置建议

| 场景 | 建议 |
|------|------|
| 纯缓存，数据可从数据库重建 | 可关闭持久化，或只留 RDB |
| 一般业务（推荐起点） | AOF 开启 + `everysec` + 混合持久化（Redis 7 默认 + `appendonly yes`） |
| 数据极其重要 | AOF `always`，并配合主从复制、异地备份 |

推荐的最小配置：

```conf
appendonly yes
appendfsync everysec
aof-use-rdb-preamble yes
save 3600 1 300 100 60 10000
```

## 动手实验

验证数据恢复（Docker 用户启动时要带 `--appendonly yes`）：

```bash
redis-cli set important-data "hello"
redis-cli bgsave                    # 手动做一次快照
# 重启 Redis（docker restart my-redis 或 systemctl restart redis）
redis-cli get important-data        # 数据还在
```

RDB 与 AOF 都关闭时，重启后数据丢失。

查看 AOF 文件内容（端口换 6380 避免与 my-redis 冲突；非 Docker 用户在配置写 `appendonly yes` 后重启）：

```bash
docker run -d --name redis-aof -p 6380:6379 redis:7 --appendonly yes
docker exec redis-aof redis-cli set foo bar
# AOF 默认每秒刷盘，如果 cat 暂时没内容，等 1 秒再看
docker exec redis-aof cat /data/appendonlydir/appendonly.aof.1.incr.aof
```

输出（RESP 协议原文）：

```text
*2
$6
SELECT
$1
0
*3
$3
set
$3
foo
$3
bar
```

`*2`、`*3` 表示命令由几个部分组成，`$6`、`$3` 表示后面字符串的字节数；开头的 `SELECT 0` 是自动记录的切库，后续每条命令同样追加。重启时重放这些命令即恢复数据。

Redis 7 起 AOF 是 `appendonlydir/` 目录下的一组文件：`appendonly.aof.1.incr.aof` 是增量日志，`appendonly.aof.1.base.rdb` 是重写时生成的全量底稿（混合持久化）。实验完清理：`docker rm -f redis-aof`。

## 小结

- RDB：定时全量快照，恢复快、文件小，但两次快照间数据丢失；`bgsave` 通过 fork 子进程避免阻塞。
- AOF：记录每条写命令，默认每秒刷盘（最多丢 1 秒）；文件过大时自动重写压缩。
- 混合持久化：AOF 文件 = RDB 全量打底 + AOF 增量，是当前推荐方案。
- 纯缓存可不开持久化；重要数据用 AOF everysec 起步。