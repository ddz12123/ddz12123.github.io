# 02 安装 Jenkins

用 **Docker Compose** 安装 Jenkins：镜像版本、数据卷、升级方式都由 `compose.yaml` 管理。

## 1. 准备工作

- 一台 2 核 4G 以上的 Linux 服务器（Jenkins 基于 Java，内存占用较高，1G 内存构建易失败）
- 已安装 Docker 与 Compose（回看 [安装Docker](../01-Docker基础/02-安装Docker.md)）

## 2. 用 Compose 启动 Jenkins

新建目录并编写 `compose.yaml`：

```bash
mkdir -p /opt/jenkins && cd /opt/jenkins
```

```yaml title="/opt/jenkins/compose.yaml"
services:
  jenkins:
    image: jenkins/jenkins:lts-jdk17   # 官方 LTS（长期支持）版
    container_name: jenkins
    restart: unless-stopped
    ports:
      - "8080:8080"      # Web 界面
      - "50000:50000"    # Agent 节点连接用，单机可不开
    environment:
      - TZ=Asia/Shanghai # 时区，不设的话构建时间显示是 UTC
    volumes:
      - ./jenkins_home:/var/jenkins_home          # 所有数据都在这，务必挂出来
      - /var/run/docker.sock:/var/run/docker.sock # 让 Jenkins 能调用宿主机 Docker（后面构建镜像用）
      - /usr/bin/docker:/usr/bin/docker           # 借用宿主机的 docker 命令行
    user: root   # 简化处理：以 root 运行以获得 docker.sock 权限
```

启动：

```bash
docker compose up -d
docker compose logs -f jenkins   # 观察启动日志
```

日志中出现下面这一行即启动完成（Ctrl+C 只退出日志跟踪，不影响容器）：

```text
jenkins  | Jenkins is fully up and running
```

> 两个挂载的作用：
> - `jenkins_home` 存 Jenkins 的全部配置、插件、任务与历史记录，挂出来后删除容器不影响数据
> - `docker.sock` 让容器里的 Jenkins 调用宿主机的 Docker 构建镜像，即 Docker outside of Docker；个人与小团队常用这种装法

## 3. 初始化设置

浏览器访问 `http://服务器IP:8080`（记得安全组放行 8080，建议只对办公网/自己 IP 放行）。

**第 1 步：解锁。** 页面要求输入初始管理员密码，取法：

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

输出是一长串十六进制随机密码（UUID 形式），整行复制粘贴到解锁页：

```text
$ docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
1a2b3c4d5e6f7890abcdef1234567890
```

**第 2 步：装插件。** 选「**安装推荐的插件**」，等它装完（取决于网络，可能要几分钟）。

> **常见问题：插件下载慢或安装中途失败。** 默认更新源在国外，国内服务器常超时报错。把 Update Site 换成清华镜像源再装：`Manage Jenkins → Plugins → Advanced Settings → Update Site`，URL 改为
>
> ```text
> https://mirrors.tuna.tsinghua.edu.cn/jenkins/updates/current/update-center.json
> ```
>
> 保存（Submit）后按提示重启 Jenkins，再回来重试安装，速度会快很多。

**第 3 步：创建管理员账号。** 设置管理员用户名与强密码，不要用 admin/123456。

## 4. 补装常用插件

进入 `Manage Jenkins → Plugins → Available plugins`，搜索安装：

| 插件 | 用途 |
|------|------|
| **SSH Agent** | 流水线里用 SSH 私钥连服务器（部署必备） |
| **NodeJS** | 提供 Node 环境给前端构建 |
| **Docker Pipeline** | 流水线里把 Docker 容器当构建环境用 |
| Blue Ocean | 更好看的流水线可视化界面（可选） |
| Localization: Chinese (Simplified) | 中文界面（可选） |

装完勾选「安装完成后重启 Jenkins」。

## 5. 配置凭据（Credentials）

后续部署要连服务器、拉私有仓库，先把这些敏感信息存成凭据。

位置：`Manage Jenkins → Credentials → System → Global credentials → Add Credentials`

### 5.1 服务器 SSH 私钥（部署用）

- **Kind**：SSH Username with private key
- **ID**：`deploy-server`（流水线里按这个 ID 引用）
- **Username**：登录服务器的用户，如 `root`
- **Private Key**：勾选 Enter directly，粘贴私钥全文

> 密钥对生成方法和 GitHub Actions 部署一样：`ssh-keygen -t ed25519` 生成，公钥追加到目标服务器的 `~/.ssh/authorized_keys`，私钥粘到这里。

### 5.2 Git 仓库凭据（拉私有仓库用）

- **Kind**：Username with password
- **ID**：`git-cred`
- **Username**：Git 账号
- **Password**：密码或 access token（GitLab/GitHub 现在基本都要求用 token）

公开仓库可以跳过这条。

## 6. 配置构建触发（Webhook）

让「git push 自动触发构建」跑起来，以 GitHub 为例：

1. Jenkins 任务配置里勾选 `GitHub hook trigger for GITScm polling`
2. GitHub 仓库 → Settings → Webhooks → Add webhook：
   - Payload URL：`http://你的Jenkins地址:8080/github-webhook/`
   - Content type：`application/json`
3. push 一次代码测试，Jenkins 应自动开始构建

GitLab 同理（装 GitLab 插件后，Webhook 地址是 `/project/任务名`）。

> Jenkins 在内网、GitHub 无法回调时，用轮询代替：任务配置里勾选「Poll SCM」，日程表填 `H/2 * * * *`（每 2 分钟检查一次仓库有无新提交）。不如 Webhook 及时，内网环境可用。

## 7. 升级与备份

```bash
# 升级：改镜像 tag 或直接拉最新 LTS，重建容器即可，数据在卷里不受影响
docker compose pull && docker compose up -d

# 备份：打包 jenkins_home 就是完整备份
tar czf jenkins-backup-$(date +%F).tar.gz jenkins_home/
```

## 小结

- 用 Compose 装 Jenkins：数据挂 `jenkins_home`，挂 `docker.sock` 让它能构建镜像
- 初始化三步：解锁密码 → 推荐插件 → 建管理员
- 必装插件：SSH Agent、NodeJS、Docker Pipeline
- 凭据里配两项：服务器 SSH 私钥（`deploy-server`）、Git 凭据（`git-cred`）
- 触发方式：优先 Webhook，内网环境用 Poll SCM
