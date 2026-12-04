# 编程学习文档

基于 [Docusaurus](https://docusaurus.io/) 搭建的中文编程教程站，包含 Python / Go / MySQL / Redis / FastAPI / SQLAlchemy 六套从入门到实战的系列教程。

## 目录结构

```
docs/
├── python/        # Python 教程
├── go/            # Go 教程
├── mysql/         # MySQL 教程
├── redis/         # Redis 教程
├── fastapi/       # FastAPI 教程
└── sqlalchemy/    # SQLAlchemy 教程
```

每套教程一个独立侧边栏（见 `sidebars.ts`），目录结构即侧边栏结构，按 `01-xxx` 数字前缀排序。

## 本地开发

环境要求：Node.js >= 20，pnpm 11。

```bash
# 安装依赖
pnpm install

# 启动开发服务（http://localhost:3000，热更新）
pnpm start

# 类型检查
pnpm typecheck

# 生产构建（产物在 build/，本地搜索索引在构建时生成）
pnpm build

# 本地预览构建产物
pnpm serve
```

> 注意：本地离线搜索（@easyops-cn/docusaurus-search-local）只在 `build` 后的产物中生效，`pnpm start` 开发模式下搜索不可用。

## 部署

部署在 GitHub Pages 的 `/coding-doc/` 子路径下，由根仓库的 `.github/workflows/deploy.yml` 统一构建和发布。

```bash
# 本地构建
pnpm build
```

构建产物在 `build/`，根仓库会把它拷贝到最终站点的 `coding-doc/` 目录。

## 写作约定

- 文档用 `.md`（按 CommonMark 解析），需要 JSX 时用 `.mdx`
- 死链会导致构建失败（`onBrokenLinks: 'throw'`），文档间互链请写相对路径到 `.md` 文件
- 新增一套教程：在 `docs/` 下建目录，并在 `sidebars.ts` 和 `docusaurus.config.ts` 的 navbar 中注册
