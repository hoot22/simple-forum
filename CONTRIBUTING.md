# 贡献指南

欢迎提 Issue 和 PR。中文交流。

## 本地开发

需要 Node 22.13+（D1 契约测试用到内置 `node:sqlite`）和 pnpm。

```bash
pnpm install
pnpm exec wrangler login
pnpm db:migrate:local
# 新建 .dev.vars，写入：SESSION_SECRET=至少32个字符的随机串
pnpm dev        # http://localhost:8788
```

没绑 D1 时会退回内存存储，重启数据就没了。

## 提交前

```bash
pnpm typecheck
pnpm test
```

没有 CI，全量测试必须本地过。

## 约定

- **少依赖、零构建**：别加前端框架、打包器、ORM、R2 之类的东西；生产依赖只有 hono。
- **无 JS 可用**：核心功能靠普通表单提交；`public/js/` 只做增强，写 DOM 用 `textContent`。
- **分层**：路由只做参数解析、调服务、渲染或重定向；规则写在 `src/services/`，页面和 `/api` 共用；存储走 `ForumStore` 接口，改 `src/db/store.ts` 时必须同时改 `memory.ts` 和 `d1.ts`，并在 `test/contract/` 补契约用例。
- **API 契约**：改 `/api` 的响应或状态码，同步 `API_CONTRACT.md`。字段只增不减，页面 HTML 不算契约。
- **迁移**：只写增量，新文件从 `0010` 起编号，不要改已发布的迁移。
- **静态资源**：新增顶层目录要加进 `public/_routes.json` 的 `exclude`。
- **字体/第三方资源**：必须可自由再分发，许可文本放 `LICENSES/`，并更新 `public/fonts/README.md`。
- **别提交**：`.dev.vars*`、密钥、你真实的 `database_id`。

## 风格

照现有代码来：2 空格、单引号、无分号、LF、中文注释写「为什么」。仓库没配 lint/format，别顺手格式化整个文件。

## PR

说清楚改了什么、为什么、怎么验证；界面改动附截图。涉及迁移或 API 变更要特别说明。
