# project-hygiene

面向长期迭代项目的开源 **Agent Skill**，遵循通用 [Agent Skills](https://agentskills.io) 规范，保持**模型中立、平台中立、轻量低 Token**，适用于 **Claude Code、Codex、Antigravity、Cursor、Windsurf、Gemini CLI、OpenCode** 等主流 AI 编程工具。

专治 AI 长期开发复杂项目时最容易失控的工程问题，同时守住兼容、数据与验收底线：

| 维度 | 核心可执行约束 |
|---|---|
| **范围与克制** | 只改本次任务直接涉及的问题，无关技术债仅记录汇报，防过度设计与无关重构 |
| **复用与样式统一** | 先搜后写、已有优先复用/扩展；同类交互统一控件形态，单一样式 token 来源 |
| **硬编码精准治理** | 重复业务参数、跨模块样式、地址/路径/端口、超时/阈值入配置；局部清晰字面量不过度抽象 |
| **安全清理旧代码** | 改版同步删死码，但禁仅凭文本搜索盲删，须排除动态调用、迁移与跨版本兼容 |
| **Fallback 红线** | 禁对同一故障堆叠多层兜底、禁静默吞错与无限重试；不同故障独立恢复须明示触发与退出条件 |
| **测试防弱化与隔离** | 分层跑测、禁写表面单测、禁借清理测试削弱有效覆盖（有依据可更新/替换）；不碰正式数据与未授权环境，性能敏感改动做前后对比 |
| **文档与规则治理** | 需求/安全规范优先于代码（冲突报缺陷）；技术文档随改随更、历史记录归档、失效临时方案才清理；高频踩坑去重沉淀且防规则膨胀 |
| **真实业务验收** | 交付前过 7 项自检，明确区分编译、单测、模拟环境与真实业务验收，并列清未验项 |

---

## 快速安装（推荐）

使用通用的 `skills` CLI，一条命令安装到主流 AI 客户端：

```bash
npx skills add bbong9/project-hygiene
```

如需全局安装（跨所有项目生效）：

```bash
npx skills add bbong9/project-hygiene -g
```

---

## 手动安装（按客户端目录）

将本仓库的 [`skills/project-hygiene`](skills/project-hygiene/SKILL.md) 目录复制或软链到对应客户端的 skills 目录即可：

| 客户端 / 平台 | 全局目录 | 项目级目录 |
|---|---|---|
| **通用标准（Codex / Cursor / 多客户端）** | `~/.agents/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Claude Code** | `~/.claude/skills/project-hygiene/` | `.claude/skills/project-hygiene/` |
| **Codex CLI** | `~/.codex/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Antigravity** | `~/.gemini/config/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Gemini CLI** | `~/.gemini/skills/project-hygiene/` | `.gemini/skills/project-hygiene/` |
| **Cursor** | `~/.cursor/skills/project-hygiene/` | `.cursor/skills/project-hygiene/` |

> **不支持 Skill 目录的工具**：直接将 [`skills/project-hygiene/SKILL.md`](skills/project-hygiene/SKILL.md) 正文合并到项目的 `AGENTS.md`、`CLAUDE.md` 或 `.cursorrules` 中即可使用。

---

## 使用方式

安装后，在持续开发、重构 UI/逻辑、代码审查或清理技术债时，Agent 会自动按需加载；也可以直接点名触发：

- `使用 project-hygiene 规范开发这个功能`
- `按 project-hygiene 检查当前改动并输出交付自检与未验项`

## License

[MIT](LICENSE)
