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

## 3. 核心标签体系（全组织统一）

- **类型（必选 1 个）**：`bug` / `enhancement` / `chore` / `documentation` / `question`
- **优先级（必选 1 个）**：`P0`（阻塞生产）/ `P1`（本周）/ `P2`（排队）/ `P3`（以后）
- **流转状态**：`needs-triage` / `needs-info` / `ready-for-agent` / `ready-for-human`
