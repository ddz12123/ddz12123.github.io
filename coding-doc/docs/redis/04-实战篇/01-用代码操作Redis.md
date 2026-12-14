# 4.1 用代码操作 Redis

真实项目通过客户端库连接 Redis。本节给出 Python、Node.js、Java 三种语言的最小示例。

## 通用步骤

无论哪种语言，操作 Redis 都是四步：

1. 安装客户端库；
2. 创建连接（host、port、密码、db）；
3. 调用与 Redis 命令同名的方法（`set` 命令 → `set()` 方法）；
4. 生产环境使用连接池（客户端库默认已管理）。

方法名与命令名几乎一一对应，命令行学到的命令可以直接迁移到代码。

## Python（redis-py）

```bash
pip install redis
```

```python
import redis

# decode_responses=True：返回 str 而不是 bytes（强烈建议加上）
r = redis.Redis(host="127.0.0.1", port=6379, db=0,
                password=None, decode_responses=True)

# ---- String ----
r.set("user:1:name", "张三", ex=3600)     # ex = 过期秒数
print(r.get("user:1:name"))               # 张三
r.incr("article:1:views")                 # 计数器 +1

# ---- Hash ----
r.hset("cart:1", mapping={"product:100": 2, "product:205": 1})
print(r.hgetall("cart:1"))                # {'product:100': '2', 'product:205': '1'}

# ---- List ----
r.lpush("queue", "task1")
print(r.rpop("queue"))                    # task1

# ---- Set ----
r.sadd("article:1:likes", 1001, 1002)
print(r.scard("article:1:likes"))         # 2

# ---- ZSet ----
r.zadd("rank", {"小明": 920, "小红": 990})
print(r.zrevrange("rank", 0, 9, withscores=True))  # [('小红', 990.0), ('小明', 920.0)]
```

说明：`decode_responses=True` 让返回值是 `str` 而不是 `bytes`，建议加上。

缓存的 Cache-Aside 写法：

```python
import json

def get_user(user_id):
    key = f"user:{user_id}"
    cached = r.get(key)
    if cached:                            # 1. 先查缓存
        return json.loads(cached)
    user = query_db(user_id)              # 2. 缓存没有，查数据库
    if user:
        r.set(key, json.dumps(user), ex=3600)  # 3. 写回缓存
    return user
```

## 2. Node.js（ioredis）

```bash
npm install ioredis
```

```javascript
const Redis = require("ioredis");
const redis = new Redis({ host: "127.0.0.1", port: 6379 });

async function main() {
  // ---- String ----
  await redis.set("user:1:name", "张三", "EX", 3600);
  console.log(await redis.get("user:1:name"));        // 张三
  await redis.incr("article:1:views");

  // ---- Hash ----
  await redis.hset("cart:1", "product:100", 2);
  console.log(await redis.hgetall("cart:1"));         // { 'product:100': '2' }

  // ---- List ----
  await redis.lpush("queue", "task1");
  console.log(await redis.rpop("queue"));             // task1

  // ---- ZSet ----
  await redis.zadd("rank", 920, "小明", 990, "小红");
  console.log(await redis.zrevrange("rank", 0, 9, "WITHSCORES"));
}

main().finally(() => redis.quit());
```

Node 生态两个主流库：`ioredis` 与官方 `node-redis`（包名 `redis`），示例以 ioredis 为准。所有方法返回 Promise，需要 `await`。

## Java（Spring Boot + Spring Data Redis）

使用 Spring Boot 的 `spring-boot-starter-data-redis`。

**pom.xml：**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

**application.yml：**

```yaml
spring:
  data:
    redis:
      host: 127.0.0.1
      port: 6379
```

**使用 StringRedisTemplate：**

```java
@Service
public class DemoService {

    @Autowired
    private StringRedisTemplate redis;

    public void demo() {
        // ---- String ----
        redis.opsForValue().set("user:1:name", "张三", Duration.ofHours(1));
        String name = redis.opsForValue().get("user:1:name");
        redis.opsForValue().increment("article:1:views");   // 计数器

        // ---- Hash ----
        redis.opsForHash().put("cart:1", "product:100", "2");
        Map<Object, Object> cart = redis.opsForHash().entries("cart:1");

        // ---- List ----
        redis.opsForList().leftPush("queue", "task1");
        String task = redis.opsForList().rightPop("queue");

        // ---- ZSet ----
        redis.opsForZSet().incrementScore("rank", "小明", 50);
        Set<String> top10 = redis.opsForZSet().reverseRange("rank", 0, 9);
    }
}
```

对应关系：`opsForValue()` → String，`opsForHash()` → Hash，`opsForList()` → List，`opsForSet()` → Set，`opsForZSet()` → ZSet。

存对象：对象 → JSON 字符串 → 存入，取出时反序列化；避免 JDK 原生序列化（可读性差、跨语言不兼容）。

## 常见坑

1. 忘记设过期时间：写缓存时确认这个 key 是否需要过期；
2. 连接数爆炸：不要每次请求都新建连接，用连接池或全局单例（三个客户端库默认已处理）；
3. 存中文乱码或拿到 bytes：Python 加 `decode_responses=True`；
4. 本地能连、服务器连不上：检查 `bind` 配置、防火墙、密码，以及云服务器安全组。

## 三语言客户端对照

| | Python | Node.js | Java（Spring Boot） |
|------|---------|---------|--------------------|
| 客户端库 | `redis`（redis-py） | `ioredis`（或官方 `redis`） | `spring-boot-starter-data-redis` |
| 创建连接 | `redis.Redis(host, port, decode_responses=True)` | `new Redis({ host, port })` | 注入 `StringRedisTemplate`（配置写在 yml） |
| set 命令写法 | `r.set("k", "v", ex=60)` | `await redis.set("k", "v", "EX", 60)` | `redis.opsForValue().set("k", "v", Duration.ofSeconds(60))` |
| 其他命令对应 | 方法名 = 命令名（`hset`、`zadd`） | 方法名 = 命令名（`hset`、`zadd`） | 按类型分组（`opsForHash()`、`opsForZSet()`） |
| 注意事项 | 记得 `decode_responses=True`，否则拿到 bytes | 所有方法返回 Promise，记得 `await` | 存对象用 JSON 字符串，别用 JDK 序列化 |

规律：方法名 ≈ 命令名，命令行学到的命令可以直接迁移到任何语言。
