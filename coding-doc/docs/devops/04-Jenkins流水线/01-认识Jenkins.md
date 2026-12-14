# 01 认识 Jenkins

Jenkins 是开源的 CI/CD（持续集成/持续部署）服务器：把「拉代码 → 安装依赖 → 构建 → 测试 → 部署」写成流水线，代码变更后自动执行。

## 1. Jenkins 的职责

一条流水线负责三件事：

- 触发：代码仓库有 push、定时任务到点，或手动点击构建
- 执行：拉代码、装依赖、构建、测试、部署，每步的输出都记录在构建日志里
- 反馈：构建成功或失败，通过页面状态、邮件、群机器人通知

只用脚本和手工操作时，一次部署的固定动作是：本地打包 → 上传到服务器 → 解压 → 重启服务。接入 Jenkins 后由流水线执行同样的动作。

## 2. Jenkins 与 GitHub Actions 的区别

两者做的事相同，区别在「谁提供跑任务的机器」：

| 对比项 | GitHub Actions | Jenkins |
|--------|----------------|---------|
| 构建机器 | GitHub 提供（云端） | **自己准备**（自己的服务器/内网机器） |
| 安装维护 | 不用装，开箱即用 | 要自己安装、升级、装插件 |
| 配置文件 | `.github/workflows/*.yml` | `Jenkinsfile` |
| 代码仓库 | 基本绑定 GitHub | GitHub / GitLab / Gitee / SVN 都行 |
| 内网项目 | 够不着内网（需自托管 runner） | 天然适合，Jenkins 就装在内网 |
| 典型场景 | 开源项目、个人项目 | **公司内部项目**（代码在内网 GitLab） |

选型：

- 代码在 GitHub 的个人/开源项目 → GitHub Actions，构建机器由 GitHub 提供
- 公司内网项目（GitLab + 内网服务器）→ Jenkins，构建机器自备，可直接访问内网

## 3. 核心概念

### 3.1 Controller 与 Agent（主从架构）

- **Controller（主节点）**：Jenkins 服务本体，提供 Web 界面、管理任务、分派工作
- **Agent（工作节点）**：真正执行构建（编译、打包）的机器

小团队一台机器兼两职即可；大团队挂多个 Agent 分担构建压力，例如单独一台机器构建前端包。

### 3.2 Job / 任务

一个 Job 是一条构建任务的定义，比如「构建部署文档站」。两种常用类型：

- **自由风格（Freestyle）**：在网页上配置构建步骤。配置只存在 Jenkins 里，不随代码版本管理，不推荐
- **流水线（Pipeline）**：流程写成 `Jenkinsfile` 随代码入库，走代码评审。这是主流，本文档只讲这种

### 3.3 Jenkinsfile

```groovy
pipeline {
    agent any
    stages {
        stage('拉代码')   { steps { checkout scm } }
        stage('构建')     { steps { sh 'npm run build' } }
        stage('部署')     { steps { sh './deploy.sh' } }
    }
}
```

与 GitHub Actions 的 yml 相同：**流程即代码**，改动走代码评审，历史可追溯。

### 3.4 插件（Plugin）

Jenkins 本体精简，能力由插件提供：Git 拉代码、SSH 部署、钉钉通知都是插件。安装 Jenkins 后先装一批常用插件，清单见下一篇。

### 3.5 凭据（Credentials）

存储敏感信息：Git 仓库账号密码、服务器 SSH 私钥、镜像仓库 token。流水线里按 ID 引用，**不把密码明文写进 Jenkinsfile**。作用等同 GitHub Actions 的 Secrets。

### 3.6 触发器（Trigger）

定义构建在什么条件下自动运行：

- **Webhook**：仓库 push 时主动通知 Jenkins，最及时，主流做法
- **定时轮询（Poll SCM）**：Jenkins 每隔几分钟检查仓库有无新提交，用于仓库无法回调内网的情况
- **定时构建（Cron）**：固定时间执行，如每天凌晨 2 点构建一次

## 4. 一条流水线的执行过程

以「前端项目自动部署」为例：

```mermaid
flowchart TD
    push["开发者 git push 到仓库"] -->|Webhook 通知| trigger["Jenkins 收到通知，触发 Job"]
    trigger --> stages["stage 1 拉取最新代码<br/>stage 2 npm install 安装依赖<br/>stage 3 npm run build 打包<br/>stage 4 把 dist/ 传到服务器，重载 Nginx"]
    stages --> notify["构建结果通知（邮件 / 钉钉 / 企业微信）"]
```

构建完成后，任务详情页的 **Stage View**（阶段视图）按阶段列出结果与耗时：

```text
┌────────────┬──────────────┬─────────────────┬─────────────┐
│ ✔ 拉取最新代码 │ ✔ npm install │ ✔ npm run build │ ✔ 部署到服务器 │
│   (2.1s)   │   (1m 12s)   │     (45.3s)     │    (8.2s)   │
└────────────┴──────────────┴─────────────────┴─────────────┘
```

某一阶段失败时对应格变红，点开可看该阶段的日志与耗时。

## 小结

- Jenkins 是装在自己机器上的 CI/CD 服务，代码变更后自动构建部署。
- 与 GitHub Actions 的区别：构建机器自备，天然适配内网。
- 核心概念：**Job** 是任务定义，**Jenkinsfile** 是流程代码，**Agent** 执行构建，**凭据**存敏感信息，**触发器**决定何时运行。
- 只讲 Pipeline（Jenkinsfile）方式，不涉及自由风格。
