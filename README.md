# project-hygiene

给长期迭代项目的 AI 编程助手用：改动前保护已有工作，执行中守住凭据与重试红线，交付时说清实际测过什么与未验边界。遵循 [Agent Skills](https://agentskills.io) 规范，模型与平台中立、单文件零依赖，适用 Claude Code、Codex、Antigravity、Gemini CLI、Cursor 等主流工具。

- **常规启用**：持续开发、重构、代码/PR 审查、清理技术债。
- **默认跳过**：纯问答、低风险机械排版文案及低风险一次性脚本。
- **强制例外**：用户显式点名，或涉及鉴权、数据/迁移、安全/凭据、关键配置等高风险场景时照常启用。
- **只读原则**：只读任务零写入（口径见 §1.1），只报告发现与证据，不改仓库或用户数据。

```bash
npx skills add bbong9/project-hygiene
```

全局安装（跨项目发现）改用 `npx skills add bbong9/project-hygiene -g`，同一客户端二选一。

因自动发现可能漏触发，高风险或关键审查建议显式点名：
- `使用 project-hygiene 规范开发这个功能`
- `按 project-hygiene 只读审查当前改动，报告发现、证据与未验项`

## 核心约束导航

完整可执行条款以 [`skills/project-hygiene/SKILL.md`](skills/project-hygiene/SKILL.md) 为唯一真源：

1. **§1 改动边界**：管授权写集、写前核查、先搜复用、新依赖与单一样式源。
2. **§2 安全重试**：管去硬编码、秘密凭据、清旧码、全链路预算、禁重放与脱敏。
3. **§3 测试止损**：管分层证据、防弱化、环境隔离、临时资源清理、止损与阻塞排查。
4. **§4 文档规则**：管规范冲突、文档分类维护、临时文档清理及规则防膨胀。
5. **§5 交付自检**：管交付前只读核验范围、复用与样式、凭据、容错、测试隔离、止损与文档、验收。

## 手动安装（按客户端目录）

将本仓库的 [`skills/project-hygiene`](skills/project-hygiene/) 复制或软链到任一客户端 skills 目录（同一客户端只选一处，避免重复发现或版本冲突）：

- **通用标准（Codex CLI / 多客户端）**
  - 全局：`~/.agents/skills/project-hygiene/`
  - 项目：`.agents/skills/project-hygiene/`
- **Claude Code**
  - 全局：`~/.claude/skills/project-hygiene/`
  - 项目：`.claude/skills/project-hygiene/`
- **Antigravity**
  - 全局：`~/.gemini/config/skills/project-hygiene/`
  - 项目：`.agents/skills/project-hygiene/`
- **Gemini CLI**
  - 全局：`~/.gemini/skills/project-hygiene/`
  - 项目：`.gemini/skills/project-hygiene/`
- **Cursor**
  - 全局：`~/.cursor/skills/project-hygiene/`
  - 项目：`.cursor/skills/project-hygiene/`

> **兼容备注**：Codex CLI 主路径遵循官方 [Codex Skills 文档](https://developers.openai.com/codex/skills/) 的 `~/.agents/skills/` 与 `.agents/skills/`，部分环境或旧习惯仍兼容 `~/.codex/skills/`。
>
> **不支持 Skill 目录的工具**：因适用条件位于 YAML frontmatter，去 YAML 导入时须一并保留。复制 [`skills/project-hygiene/SKILL.md`](skills/project-hygiene/SKILL.md) 正文（`# Project Hygiene` 起）并入 `AGENTS.md`、`CLAUDE.md`、`.cursor/rules/` 或 `.cursorrules` 时，须在正文前补上以下适用条件声明（与原生 Skill 的 YAML `description` 一致，加载方式取决于客户端）：
>
> ```markdown
> **Project Hygiene 适用条件**
> - **适用范围**：长期迭代项目的持续开发、重构、代码/PR 审查、清理技术债。
> - **默认跳过**：纯问答、低风险机械排版文案及低风险一次性脚本。
> - **强制例外**：显式点名，或涉及鉴权、凭据、数据及迁移、关键配置等高风险场景时照常启用。
> ```

## License

[MIT](LICENSE)
