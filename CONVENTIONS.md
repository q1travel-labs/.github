# q1travel-labs 协作与中英双语维护规范

本组织遵循非英语母语工程团队通行的 **「Machine in English, Humans in Native（机器读的用英文，人读的用母语）」** 边界分层原则：既保证 Git、CI、包管理与自动化脚本 100% 稳定，又保证业务讨论、需求验收零表达损耗。

## 1. 中英文边界划分（5 条铁律）

| 维度 | 语言规范 | 原因 | 正确示例 | 反例（禁止） |
| :--- | :--- | :--- | :--- | :--- |
| **代码、标识符、文件名、分支名、Label** | **纯英文**（kebab-case / camelCase） | 给编译器、Git、URL、CLI 与脚本解析 | `ci/pr-title-lint`, `needs-triage` | `feat/登录改版` |
| **PR 标题（Squash 后即 Git Commit）** | **英文协议头 + 中文业务说明** | 机器读前缀生成日志，人一眼读懂改动 | `fix(deploy): 放宽回滚超时 (#1725)` | `feat(登录): ...` / `文档：...` |
| **Issue 标题与正文** | **中文为主**（术语与报错保留英文原文） | 精准表达业务场景与验收标准；不加 `[bug]` 括号，靠 Label 分类 | `回滚预览（mode=plan）120 秒超时` | `[bug] rollback timeout` |
| **PR 正文、设计文档、评审评论** | **中文为主**（接口/路径/日志原文不强行翻译） | 降低理解成本，避免强翻产生歧义 | `GET /v1/identity 返回 401` | 强翻成“获取身份接口” |
| **公开包与对外文档** | 按受众决定（核心 API 术语保持英文一致） | 面向中文开发者可中文文档+英文 API；面向全球开源则提供英文 `README.md` + `README.zh-CN.md` | `@q1travel/app-authorization` | 同一文档中同一 API 多种叫法 |

## 2. PR 标题门禁（已由 CI 自动强制）

所有业务仓接入 `.github/workflows/pr-title.yml`（复用本仓 `pr-title-lint.yml`）：

- 格式：`type(scope): 简洁中文或英文说明 (#议题号)`
- 允许 `type`：`feat` | `fix` | `chore` | `docs` | `refactor` | `test` | `ci` | `perf` | `style` | `build` | `revert`
- `scope` 可选，但必须是**英文小写**（禁止中文 scope）；冒号后必须有半角空格
- 机器人账号（`renovate[bot]`、`dependabot[bot]`、`github-actions[bot]`）自动放行
- 默认跑在组织自托管执行器 `q1-light`；公开仓库用不了自托管执行器，调用时传 `with: runner: '"ubuntu-latest"'`

## 3. 核心标签体系（全组织统一）

- **类型（必选 1 个）**：`bug` / `enhancement` / `chore` / `documentation` / `question`
- **优先级（必选 1 个）**：`P0`（阻塞生产）/ `P1`（本周）/ `P2`（排队）/ `P3`（以后）
- **流转状态**：`needs-triage` / `needs-info` / `ready-for-agent` / `ready-for-human`

## 4. `.gitignore` 基线规范（全组织统一）

参考硅谷团队通行的「三层分工 + 默认全拦密钥」原则：

- **本机全局（`~/.gitignore_global`）**：个人电脑系统与编辑器偏好（`.DS_Store`、`*.swp` 等）。
- **仓库级（`<repo>/.gitignore`）**：统一采用下方基线，再按技术栈（Next.js / NestJS / Vite / Chrome 扩展 / Wrangler / Playwright）追加 2–5 行特有产物目录；**禁止**整段粘贴无关语言/框架模板。
- **两条硬线**：
  1. **密钥默认全拦、只白名单放行示例**：统一写 `.env` + `.env.*` + `!.env.example`（再加 `*.pem`、`*.key`、`.dev.vars*`），不要只枚举 `.env.local` 等固定文件名；同时由 `gitleaks` 门禁做第二道防线。
  2. **AI 与工作树状态隔离**：团队共享规范入库（`AGENTS.md`、`.claude/agents/`），本机临时状态一律忽略（`/.local/`、`/.worktrees/`、`/.ci-worktrees/`、`/.claude/worktrees/`、`/.claude/settings.local.json`）。

```gitignore
# Dependencies
node_modules/
.pnpm-store/

# Build & TypeScript
dist/
build/
*.tsbuildinfo

# Test & coverage
coverage/
.nyc_output/

# Environment & secrets
.env
.env.*
!.env.example
*.pem
*.key

# Logs & temp
logs/
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.pnpm-debug.log*
.tmp/
tmp/

# OS & Editors
.DS_Store
Thumbs.db
.idea/
.vscode/*
!.vscode/extensions.json
*.swp
*.swo

# Local AI agent & worktree state
/.local/
/.worktrees/
/.ci-worktrees/
/.claude/worktrees/
/.claude/settings.local.json
```
