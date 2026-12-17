# project-hygiene

面向长期迭代项目的开源 **Agent Skill**，遵循通用 [Agent Skills](https://agentskills.io) 规范，保持**模型中立、平台中立、轻量可控**，适用于 **Claude Code、Codex、Antigravity、Cursor、Windsurf、Gemini CLI、OpenCode** 等主流 AI 编程工具。

专治 AI 长期开发复杂项目时最容易失控的工程问题，同时守住兼容、凭据、数据与验收底线：

| 维度 | 核心可执行约束 |
|---|---|
| **范围与克制** | 仅处理授权范围内本次任务涉及的改动，保留并区分工作区原有改动；只读审查仅报告不改文件；无关技术债仅记录汇报 |
| **复用、依赖与样式** | 先搜后写、优先复用/扩参；标准库与现有依赖无法合理满足再引新依赖并同步清单与纳管锁文件（如有）；单一样式源，无基准时仅收口本次新增或修改的复用样式 |
| **硬编码与凭据脱敏** | 重复业务参数、地址/路径/端口、超时/阈值入配置或常量，局部清晰字面量不过度抽象；代码、日志、夹具、文档、报错与交付证据禁写真实凭据与敏感个人数据 |
| **安全清理旧代码** | 改版同步删死码，禁仅凭静态文本搜索盲删，按适用项排除动态调用、迁移与跨版本兼容，存疑保留并注释 |
| **Fallback 红线** | 禁对同一故障堆叠多层兜底、禁静默吞错与无限重试；不同故障独立恢复须明示触发与退出/删除条件 |
| **测试防弱化与隔离** | 按风险分层验证、禁写表面单测、禁借清理测试削弱有效覆盖（有依据可更新/替换）；不碰正式数据与未授权环境，性能敏感改动做前后对比或明示未量化 |
| **文档与规则治理** | 需求/安全规范优先于代码（冲突报缺陷）；技术文档随改随更、历史记录归档、失效临时方案才清理；高频踩坑在授权范围内去重沉淀且防膨胀 |
| **真实业务验收** | 交付前过 7 项自检（仅核适用项），按已确认需求及变更分列编译、单测、模拟、真实环境验证、用户验收与未验项 |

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

将本仓库的 [`skills/project-hygiene`](skills/project-hygiene/SKILL.md) 目录复制或软链到对应客户端的 skills 目录即可（同一客户端选一处目录即可，避免重复发现或版本冲突）：

| 客户端 / 平台 | 全局目录 | 项目级目录 |
|---|---|---|
| **通用标准（Codex CLI / 多客户端）** | `~/.agents/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Claude Code** | `~/.claude/skills/project-hygiene/` | `.claude/skills/project-hygiene/` |
| **Antigravity** | `~/.gemini/config/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Gemini CLI** | `~/.gemini/skills/project-hygiene/` | `.gemini/skills/project-hygiene/` |
| **Cursor** | `~/.cursor/skills/project-hygiene/` | `.cursor/skills/project-hygiene/` |

> **兼容备注**：Codex CLI 主路径遵循官方 [Codex Skills 文档](https://developers.openai.com/codex/skills/) 的 `~/.agents/skills/` 与 `.agents/skills/`，部分环境或旧习惯仍兼容 `~/.codex/skills/`。
>
> **不支持 Skill 目录的工具**：可将 [`skills/project-hygiene/SKILL.md`](skills/project-hygiene/SKILL.md) 正文合并到项目的 `AGENTS.md`、`CLAUDE.md` 或 `.cursorrules` 中。注意：并入规则文件后，正文可能随项目指令进入上下文，实际加载方式取决于客户端。

---

## 使用方式

安装后，支持自动发现的客户端可按描述按需加载（不保证每次自动触发），也可以显式点名触发；纯问答、机械排版/文案微调及低风险一次性脚本默认跳过，关键代码审查或高风险改动建议显式点名：

- `使用 project-hygiene 规范开发这个功能`
- `按 project-hygiene 审查当前改动并输出交付自检与未验项`

## License

[MIT](LICENSE)
