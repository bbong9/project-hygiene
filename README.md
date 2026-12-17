# project-hygiene

面向长期迭代项目的开源 **Agent Skill**，遵循通用 [Agent Skills](https://agentskills.io) 规范，适用于 **Claude Code、Codex、Antigravity、Cursor、Windsurf、Gemini CLI、OpenCode** 等主流 AI 编程工具与模型。

专治 AI 长期开发复杂项目时最常见的 6 类失控问题：

| 痛点 | 规范里的硬动作 |
|---|---|
| **样式与组件割裂** | 改动前先查现有 UI/token/组件，同类交互统一控件形态，单一样式源 |
| **重复造轮子** | 先搜后写，已有即复用、缺能力优先加参数扩展，禁止复制改名另起一套 |
| **硬编码泛滥** | 尺寸/配色/超时/端口/路径等一律走常量、配置、token 或自适应布局 |
| **旧代码残留** | 改版即在同一次改动内删除旧实现与注释废码，并全局检索确认零引用 |
| **Fallback 层层堆叠** | 默认禁止预写 fallback；仅已实证兼容边界允许单层，须注明兼容对象与删除条件 |
| **文档堆积且过期** | 改结构/规范随手同步文档，与代码冲突的过期文档直接修正或删除 |

另含「测试分层运行、不写表面单测、两轮未修好停手止损、高频踩坑沉淀进规则」及收尾前的 **6 项交付自检清单**。

---

## 快速安装（推荐）

使用通用的 `skills` CLI，一条命令安装到任意主流 AI 客户端（Claude Code / Codex / Cursor / Antigravity / Windsurf / Gemini CLI / OpenCode 等）：

```bash
npx skills add bbong9/project-hygiene
```

如需全局安装（跨所有项目生效）：

```bash
npx skills add bbong9/project-hygiene -g
```

---

## 手动安装（按客户端目录）

只需将本仓库的 [`skills/project-hygiene`](skills/project-hygiene/SKILL.md) 目录复制或软链到对应客户端的 skills 目录即可：

| 客户端 / 平台 | 全局目录 | 项目级目录 |
|---|---|---|
| **通用标准（Codex / Cursor / 多客户端）** | `~/.agents/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Claude Code** | `~/.claude/skills/project-hygiene/` | `.claude/skills/project-hygiene/` |
| **Codex CLI** | `~/.codex/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Antigravity** | `~/.gemini/config/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Gemini CLI** | `~/.gemini/skills/project-hygiene/` | `.gemini/skills/project-hygiene/` |
| **Cursor** | `~/.cursor/skills/project-hygiene/` | `.cursor/skills/project-hygiene/` |

> **不支持 Skill 目录的工具**（如网页对话或只读规则文件的编辑器）：直接将 [`skills/project-hygiene/SKILL.md`](skills/project-hygiene/SKILL.md) 正文合并到项目的 `AGENTS.md`、`CLAUDE.md` 或 `.cursorrules` 中即可使用。

---

## 使用方式

安装后，在持续开发、重构 UI/逻辑、代码审查或清理技术债时，Agent 会根据场景自动加载；也可以在对话中直接点名触发：

- `使用 project-hygiene 规范开发这个功能`
- `按 project-hygiene 检查当前改动，清理残留旧代码、多余 fallback 和过期文档`

## License

[MIT](LICENSE)
