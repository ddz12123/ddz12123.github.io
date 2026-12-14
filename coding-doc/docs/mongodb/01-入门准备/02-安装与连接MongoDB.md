# 1.2 安装与连接 MongoDB

本地用 Docker 启动 MongoDB（官方社区版镜像），客户端用官方 Shell `mongosh`。

## 启动容器

```bash
docker run --name mongodb-tutorial -d -p 27017:27017 mongodb/mongodb-community-server:latest
```

| 参数 | 说明 |
| --- | --- |
| `--name mongodb-tutorial` | 容器名 |
| `-d` | 后台运行 |
| `-p 27017:27017` | 本机 27017 映射到容器 27017 |

查看与管理容器：

```bash
docker ps
docker stop mongodb-tutorial
docker start mongodb-tutorial
```

## 连接

```bash
mongosh "mongodb://127.0.0.1:27017"
```

提示符为 `test>` 表示当前上下文在默认 `test` 数据库。首次连接某个数据库前先 `use` 切换（见下方命令），数据库在写入第一条数据时才真正创建（见 1.3）。

## 常用连接命令

```javascript
show dbs          // 查看全部数据库
use mongodb_tutorial   // 切换数据库
db                // 查看当前数据库
show collections  // 查看当前库的集合
exit              // 退出 mongosh
```

## 第一条数据

```javascript
use mongodb_tutorial

db.users.insertOne({
  username: "zhangsan",
  email: "zhangsan@example.com",
  age: 18,
  createdAt: new Date()
})

db.users.find()
```

返回文档中带自动生成的 `_id: ObjectId("...")`，`createdAt` 显示为 ISODate 形式。

## 认证说明

上述启动方式未开启认证，仅适合本地学习。生产环境必须开启认证（创建业务用户、连接字符串带账号），且不得把数据库端口直接暴露到公网；细节见 5.1。
