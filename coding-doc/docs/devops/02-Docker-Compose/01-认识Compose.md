# 01 认识 Compose

Docker Compose 用一个 YAML 文件描述多容器服务的镜像、网络、卷、环境变量和依赖关系，用 `docker compose up -d` 一并启动。

## 1. 从 docker run 到 compose.yaml

手动启动一套「应用 + 数据库」需执行：

```bash
docker network create mynet
docker volume create mysql-data
docker run -d --name db --network mynet -e MYSQL_ROOT_PASSWORD=123456 -v mysql-data:/var/lib/mysql mysql:8.0
docker run -d --name api --network mynet -p 8000:8000 myapi:1.0
```

问题：命令长、启动顺序与参数靠人工维护、配置无法进版本控制共享。

**把配置写进 YAML 文件**，一条命令启动整套服务：

```bash
docker compose up -d
```

## 2. 第一个 compose.yaml

在项目目录下创建 `compose.yaml`：

```yaml
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: "123456"
    volumes:
      - mysql-data:/var/lib/mysql

  api:
    image: myapi:1.0
    ports:
      - "8000:8000"
    depends_on:
      - db

volumes:
  mysql-data:
```

启动、查看、停止：

```bash
# 启动全部服务（-d 后台运行）
docker compose up -d

# 查看状态
docker compose ps

# 全部停掉并删除容器
docker compose down
```

`docker compose up -d` 首次运行回显（项目目录名 `demo`）：

```text
[+] Running 4/4
 ✔ Network "demo_default"     Created   0.1s
 ✔ Volume  "demo_mysql-data"  Created   0.1s
 ✔ Container "demo-db-1"      Started   2.4s
 ✔ Container "demo-api-1"     Started   0.9s
```

`docker compose ps`：

```text
NAME         IMAGE       COMMAND                  SERVICE   CREATED         STATUS          PORTS
demo-api-1   myapi:1.0   "uvicorn main:app --…"   api       5 seconds ago   Up 4 seconds    0.0.0.0:8000->8000/tcp
demo-db-1    mysql:8.0   "docker-entrypoint.s…"   db        7 seconds ago   Up 6 seconds    3306/tcp, 33060/tcp
```

Compose 自动创建项目专属网络（`demo_default`），所有服务在其中，服务名（`db`、`api`）直接作主机名互访。

## 3. 文件名与版本说明

**文件名**：官方推荐 `compose.yaml`，也兼容 `compose.yml`、`docker-compose.yml`、`docker-compose.yaml`，Compose 按此顺序查找。

**`version:`**：老教程的 `version: "3.8"` 已被 Compose v2 废弃，写了会有警告。直接从 `services:` 开始写。

**命令**：`docker compose`（空格，v2）与 `docker-compose`（横线，v1，已停止维护）。本教程用 v2。

## 4. Compose 文件的骨架

```yaml
services:    # 核心：每个容器是一个服务
  服务名1:
    ...
  服务名2:
    ...

volumes:     # 声明命名卷（可选）
  卷名:

networks:    # 声明自定义网络（可选，通常用默认的就够）
  网络名:

configs:     # 配置文件管理（可选，进阶用法）
  ...
```

| docker run 参数 | Compose 字段 |
|----------------|--------------|
| 镜像名 | `image` |
| `--name` | `container_name`（或默认用服务名） |
| `-p 8000:8000` | `ports` |
| `-e KEY=VALUE` | `environment` |
| `-v xxx:/path` | `volumes` |
| `--restart` | `restart` |
| `--network` | `networks`（通常省略，用默认网络） |

## 5. 服务间如何互相访问

规则：**服务名就是主机名。**

`api` 连数据库，连接串写服务名 `db`：

```text
mysql+pymysql://root:123456@db:3306/demo
```

不需关心 IP，不需手动建网络。

## 6. depends_on：控制启动顺序

`depends_on` 让 `api` 在 `db` 之后启动。默认只保证容器启动，不保证 MySQL 已能接受连接；配合健康检查等就绪：

```yaml
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: "123456"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 3s
      retries: 10

  api:
    image: myapi:1.0
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy   # 等 db 健康检查通过才启动
```

## 小结

- Compose 把多容器启动配置写进 `compose.yaml`，一条 `docker compose up -d` 拉起整套服务。
- 不写 `version:`，用 `docker compose`（空格）。
- Compose 自动创建项目网络，**服务名即主机名**。
- `depends_on` + `healthcheck` 做到「等数据库就绪再启动应用」。
