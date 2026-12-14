# 03 Compose 常用命令

Compose 日常命令。所有命令在 `compose.yaml` 所在目录执行，或用 `-f` 指定文件。

## 1. 启动与停止

```bash
# 启动全部服务（自动创建网络、卷、容器）
docker compose up -d

# 只启动某个服务（及其依赖）
docker compose up -d api

# 停止并删除容器、网络（卷和镜像保留）
docker compose down

# 停止并连命名卷一起删（数据会丢！慎用）
docker compose down -v

# 只是暂停/恢复，不删容器
docker compose stop
docker compose start
docker compose restart          # 重启全部
docker compose restart api      # 只重启 api
```

`up` 与 `start` 区别：`up` 对比配置，配置变化时**重建**容器；`start` 只把停止的容器再跑起来。改了 `compose.yaml` 后再 `up -d`，Compose 只重建变化的服务。

## 2. 代码更新后的重新部署

```bash
# 用 build 构建的服务：重新构建并重建容器
docker compose up -d --build

# 用现成镜像的服务：先拉新镜像再重建
docker compose pull
docker compose up -d
```

强制重建某个服务：

```bash
docker compose up -d --build --force-recreate api
```

## 3. 查看状态与日志

```bash
# 查看各服务状态（STATUS 列：Up 运行中，Exited 已退出；配了 healthcheck 的服务还会带 healthy 标记）
docker compose ps

# 看全部服务的日志
docker compose logs

# 实时跟踪某个服务的日志（最常用）
docker compose logs -f api

# 只看最后 100 行
docker compose logs --tail 100 api

# 查看各服务资源占用
docker compose stats
```

`docker compose ps` 输出（demo 项目）：

```text
NAME         IMAGE       COMMAND                  SERVICE   CREATED          STATUS                    PORTS
demo-api-1   myapi:1.0   "uvicorn main:app --…"   api       36 seconds ago   Up 35 seconds             0.0.0.0:8000->8000/tcp
demo-db-1    mysql:8.0   "docker-entrypoint.s…"   db        40 seconds ago   Up 39 seconds (healthy)   3306/tcp, 33060/tcp
```

比 `docker ps` 多 `SERVICE` 列；`(healthy)` 表示健康检查通过，未配 healthcheck 的服务无此标记。

`docker compose logs -f api` 每行以容器名开头，`Ctrl+C` 退出：

```text
demo-api-1  | INFO:     Started server process [1]
demo-api-1  | INFO:     Waiting for application startup.
demo-api-1  | INFO:     Application startup complete.
demo-api-1  | INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
demo-api-1  | INFO:     192.168.65.1:52844 - "GET / HTTP/1.1" 200 OK
```

## 4. 在服务里执行命令

```bash
# 进入 api 服务的容器开 shell
docker compose exec api bash        # 没有 bash 就换 sh

# 直接执行单条命令
docker compose exec db mysql -uroot -p123456

# 起一个一次性容器跑命令（比如数据库迁移），跑完就删
docker compose run --rm api alembic upgrade head
```

`exec` 进入**正在运行**的容器；`run` 新起临时容器执行命令。

## 5. 构建相关

```bash
# 手动构建（不启动）
docker compose build

# 不用缓存，完全重新构建
docker compose build --no-cache api
```

## 6. 校验与调试

```bash
# 校验 compose.yaml 语法，并输出最终生效的完整配置
# （会把 .env 变量替换成实际值，排查配置问题超好用）
docker compose config

# 查看某服务最终生效的配置
docker compose config api
```

输出为变量替换后的最终 YAML。如 `compose.yaml` 写 `MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}`、同目录 `.env` 为 `DB_PASSWORD=123456`，输出片段：

```yaml
name: demo
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: "123456"
    networks:
      demo_default: null
# ...(其余字段略)...
networks:
  demo_default:
    name: demo_default
```

输出仍为 `${DB_PASSWORD}` 字面量时，变量无来源（`.env` 不在当前目录、变量名不一致）。写完配置先 `docker compose config` 检查缩进、变量未定义等问题。

## 7. 多环境：用 -f 叠加配置文件

开发与生产差异（端口、挂载、环境变量）拆成多个文件叠加：

```bash
# 基础配置 + 生产覆盖
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

`compose.prod.yaml` 只写差异，同名字段覆盖基础文件：

```yaml
services:
  api:
    restart: unless-stopped
    ports:
      - "127.0.0.1:8000:8000"   # 生产只绑本机，前面挡 Nginx
```

## 8. 项目名的概念

Compose 用「项目名」隔离不同项目（默认目录名），容器、网络、卷带项目名前缀，如 `blog-api-1`、`blog_default`。

```bash
# 指定项目名（同一套配置起多套环境时有用）
docker compose -p blog-test up -d

# 查看机器上所有 compose 项目
docker compose ls
```

`docker compose ls` 输出：

```text
NAME                STATUS       CONFIG FILES
blog                running(4)   /opt/blog/compose.yaml
blog-test           running(4)   /opt/blog/compose.yaml
fullstack-demo      exited(4)    /home/me/fullstack-demo/compose.yaml
```

同一份 `/opt/blog/compose.yaml` 可用 `-p` 起 `blog`、`blog-test` 两套互不影响的环境；`STATUS` 数字为该项目容器数。

## 9. 命令速查表

| 场景 | 命令 |
|------|------|
| 启动 / 后台启动 | `docker compose up -d` |
| 停止并清理 | `docker compose down` |
| 发新版（自己构建的镜像） | `docker compose up -d --build` |
| 发新版（拉远程镜像） | `docker compose pull && docker compose up -d` |
| 看状态 | `docker compose ps` |
| 追日志 | `docker compose logs -f 服务名` |
| 进容器 | `docker compose exec 服务名 bash` |
| 一次性命令 | `docker compose run --rm 服务名 命令` |
| 检查配置 | `docker compose config` |

## 小结

- 日常操作：`up -d`、`down`、`ps`、`logs -f`、`exec`。
- 发新版：自建镜像 `up -d --build`，远程镜像 `pull` + `up -d`。
- `docker compose config` 排查配置。
- `down -v` 删除数据卷，执行前确认。
