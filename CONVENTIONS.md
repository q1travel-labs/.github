# q1travel-labs 协作与双语规范

本组织采用业界通行的 **「机器接口英文，人类沟通母语」** 双语维护原则：

| 维度 | 语言规范 | 示例 |
| :--- | :--- | :--- |
| **代码、标识符、分支名、目录名** | 纯英文（kebab-case / camelCase） | `feat/oauth-pkce`, `createAuthRuntime` |
| **PR 标题（即 Squash 后的 Commit）** | **英文前缀 + 中文说明** | `fix(deploy): 放宽回滚预览超时到 300 秒 (#1725)` |
| **Issue 标题与正文** | **纯中文**（不加 `[bug]` 方括号，靠标签分类） | `回滚预览 120 秒超时` + 标签 `bug`, `P1` |
| **PR 正文、设计文档、评论** | **中文为主**，代码/接口/报错原文保留英文 | `## 为什么 / ## 做法 / ## 验证` |
| **公开包 / 外部文档** | 按受众决定（核心 API 术语保持英文一致） | `@q1travel/app-authorization` |

## 核心标签体系（全组织统一）

- **类型（必选 1 个）**：`bug` / `enhancement` / `chore` / `documentation` / `question`
- **优先级（必选 1 个）**：`P0`（阻塞生产）/ `P1`（本周）/ `P2`（排队）/ `P3`（以后）
- **流转状态**：`needs-triage` / `needs-info` / `ready-for-agent` / `ready-for-human`
