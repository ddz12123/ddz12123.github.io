# 01 认识 GitHub Actions

## 1. GitHub Actions 是什么

GitHub Actions 是 GitHub 托管的 CI/CD 服务：push、Pull Request 等事件发生时，GitHub 在云端 runner 上按仓库内的 workflow 文件自动执行构建、测试、部署。无需自建服务器与维护成本。本仓库根目录的 `.github/workflows/deploy.yml` 即一个实际工作流（构建两个文档站并发布到 GitHub Pages）。

## 2. 与 Jenkins 的区别

| 对比项 | GitHub Actions | Jenkins |
| --- | --- | --- |
| 运行环境 | GitHub 托管 runner，开箱即用 | 自行准备服务器，安装 Controller 与 Agent |
| 配置文件 | 仓库内 workflow YAML（`.github/workflows/*.yml`） | 仓库内 Jenkinsfile |
| 扩展方式 | Actions 市场，复用现成 step | 插件市场，插件数量多 |
| 成本 | 公共仓库免费；私有仓库按分钟计费，有免费额度 | 服务器与维护成本自理 |
| 适用场景 | 项目在 GitHub 上、常规构建部署 | 需访问内网、特殊硬件、已有 Jenkins 环境 |

新建项目在 GitHub 上时默认用 GitHub Actions；环境特殊（内网、专用机器）用自建 Jenkins。

## 3. 核心概念

```yaml
name: build
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo Hello Actions
```

| 概念 | 说明 | 对应代码 |
| --- | --- | --- |
| workflow | 一条流水线的 YAML 文件，位于 `.github/workflows/`；`name` 为显示名 | 整个文件 |
| event | 触发时机 | `on: [push]` |
| job | 同一 runner 上按序执行的一组 step | `build` |
| step | 一步操作：`uses:` 复用现成 Action，`run:` 执行命令 | checkout（拉取代码）、echo |
| runner | 执行任务的云端机器 | `runs-on: ubuntu-latest` |
| secrets | 仓库设置中的敏感配置，日志自动打码，workflow 中以 `${{ secrets.XXX }}` 读取 | 第二节部署使用 |

## 4. 执行流程

1. push 代码；
2. GitHub 匹配触发条件对应的 workflow；
3. 分配一台 `runs-on` 指定的 runner；
4. checkout 拉取代码，后续 step 依次执行（装依赖、构建、部署），日志可在 Actions 页面查看；
5. 全部成功为绿色，任一步失败整条流水线标红并定位到具体 step。

runner 为一次性环境：任务结束即销毁，每次运行都从零开始，因此装依赖、设缓存等环境准备必须写进 workflow，不能依赖上次运行残留的状态；缓存（cache）用于跳过重复下载。

部署静态网站的完整配置见下一节：[02 用 GitHub Actions 部署静态网站到服务器](02-部署静态网站到服务器.md)。
