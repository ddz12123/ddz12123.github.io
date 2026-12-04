# ddz12123.github.io

个人站点仓库，用 GitHub Pages 同时部署两个独立站点。

| 站点 | 目录 | 线上地址 |
| --- | --- | --- |
| 知识小屋 | `rspress-blog/` | https://ddz12123.github.io/rspress-blog/ |
| 编程学习文档 | `coding-doc/` | https://ddz12123.github.io/coding-doc/ |

根目录的 `index.html` 是站点入口页，链接到上面两个子站点。

## 目录结构

```
.
├── index.html                  # 根路径入口页
├── rspress-blog/               # 知识小屋（Rspress）
├── coding-doc/                 # 编程学习文档（Docusaurus）
└── .github/workflows/
    └── deploy.yml              # 构建两个站点并发布 GitHub Pages
```

## 本地开发

两个项目依赖独立安装，互不影响。

### 知识小屋

```bash
cd rspress-blog
pnpm install
pnpm dev        # 本地开发
pnpm build      # 生产构建，产物在 dist/
```

### 编程学习文档

```bash
cd coding-doc
pnpm install
pnpm start      # 本地开发
pnpm build      # 生产构建，产物在 build/
```

## 部署

推送到 `main` 分支后，`.github/workflows/deploy.yml` 会自动：

1. 安装并构建 `rspress-blog`
2. 安装并构建 `coding-doc`
3. 把两个产物和根入口页组装到 `dist/`
4. 通过 GitHub Pages 发布

最终发布结构：

```
dist/
├── index.html
├── rspress-blog/
└── coding-doc/
```

首次部署前需要在 GitHub 仓库的 `Settings → Pages` 里，把 `Build and deployment` 的 Source 选为 **GitHub Actions**。

> GitHub Pages 对免费账号要求仓库为 public。如果仓库是 private，需要开通 GitHub Pro 或把仓库设为公开。

## 子路径说明

两个站点都部署在同一个用户站点下：

- `rspress-blog` 配置了 `base: '/rspress-blog/'`
- `coding-doc` 配置了 `baseUrl: '/coding-doc/'`

如果以后要改路径，需要同时改这两个配置、`deploy.yml` 里的拷贝目录，以及根 `index.html` 的链接。

文档站里的 Monaco、Pyodide、Go WASM 等静态资源已经按 `baseUrl` 或相对路径处理，不依赖站点根路径。

## 其他

- CI 使用 Node 22 + pnpm 11。
- 文档站需要完整 git 历史来展示「最后更新时间」，所以 checkout 开了 `fetch-depth: 0`。
- `coding-doc/static/go-wasm/main.wasm` 是本地编译产物，不提交 git；部署使用已提交的 `main.wasm.gz`。
