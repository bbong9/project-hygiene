# project-hygiene

面向长期迭代项目的开源 **Agent Skill**，遵循通用 [Agent Skills](https://agentskills.io) 规范，保持**模型中立、平台中立、轻量可控**，适用于支持 Agent Skills 规范的主流 AI 编程工具（如 **Claude Code、Codex、Antigravity、Gemini CLI、Cursor** 等）。

专治 AI 长期开发复杂项目时最容易失控的工程问题，同时守住兼容、凭据、数据与验收底线：

| 维度 | 核心可执行约束 |
|---|---|
| **范围与克制** | 限授权范围，写前辨明已有与未跟踪改动并保留现场、禁未授权丢弃或改变共享/远端/正式状态的不可逆操作（本任务分支内提交按项目规则与授权）；只读审查仅报告不写入；交付前再核实际变更 |
| **复用、依赖与样式** | 按项目结构先搜后写、优先复用/扩参（允许数据规模/设备/无障碍合理差异）；标准库与现有依赖无法满足再引依赖并同步清单与纳管锁文件（如有）；单一样式源，不擅建 `DESIGN.md` 等设计规范文件 |
| **硬编码与凭据脱敏** | 运行代码随部署/机器变化的地址/路径/端口经配置或环境解析提供（夹具/示例/本地开发脚本与本地开发安全默认值除外），重复参数入配置或常量；代码、日志、夹具、文档、报错与证据禁写真实凭据与隐私数据 |
| **安全清理旧代码** | 改版同步删死码，禁仅凭静态文本搜索盲删，按适用项排除公开导出 API/跨仓契约/CLI 接口、动态调用、序列化/配置、迁移与跨版本兼容，存疑保留并注释 |
| **容错、恢复与重试** | 新旧功能禁无依据猜测性兜底、禁吞错/无限重试/越界恢复，同一逻辑操作全链路（含 SDK/网关内置重试）共享单一总预算；长期/分阶段明示条件与预算，临时兜底单行标「兼容对象 + 删除条件」；有副作用操作（代码与代理自身均适用）超时/未知禁盲重放 |
| **测试、隔离与止损** | 禁新增表面单测（外部契约与回归风险简单逻辑除外）、禁削弱覆盖/mock 核心/只报重跑变绿；不碰真实数据/正式配置/在用正式实例与未授权环境，仅安全清自建临时资源；性能对比同口径，未量化或不可比禁宣称收益；连败 2 轮停盲改（交代试错范围、禁整文件回退），凭新可观测事实或人工新方向复改，再连败 2 轮或达上限交人工 |
| **文档与规则治理** | 约束性规范（需求/安全/授权）优先于代码，疑过时请确认真源；仅现状技术文档随改随更、历史归档；高频踩坑在授权内去重沉淀且防膨胀 |
| **真实业务验收** | 验正向行为、原故障与既有回归，分证据层级列明待用户验收状态与未验项（未复现或仅模拟标未验与局限，禁宣称真环境已通过）；交付前过 7 项自检 |

---

## 快速安装（推荐）

使用通用的 `skills` CLI，一条命令安装到主流 AI 客户端：

```bash
npx skills add bbong9/project-hygiene
```

如需全局安装（供该客户端跨项目发现）：

```bash
npx skills add bbong9/project-hygiene -g
```

---

## 手动安装（按客户端目录）

以下为常见客户端目录示例（其余工具按各自官方文档或通用 `.agents/skills/` 规范配置）；将本仓库的 [`skills/project-hygiene`](skills/project-hygiene/) 目录复制或软链到对应客户端的 skills 目录即可（同一客户端选一处目录即可，避免重复发现或版本冲突）：

| 客户端 / 平台 | 全局目录 | 项目级目录 |
|---|---|---|
| **通用标准（Codex CLI / 多客户端）** | `~/.agents/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Claude Code** | `~/.claude/skills/project-hygiene/` | `.claude/skills/project-hygiene/` |
| **Antigravity** | `~/.gemini/config/skills/project-hygiene/` | `.agents/skills/project-hygiene/` |
| **Gemini CLI** | `~/.gemini/skills/project-hygiene/` | `.gemini/skills/project-hygiene/` |
| **Cursor** | `~/.cursor/skills/project-hygiene/` | `.cursor/skills/project-hygiene/` |

> **兼容备注**：Codex CLI 主路径遵循官方 [Codex Skills 文档](https://developers.openai.com/codex/skills/) 的 `~/.agents/skills/` 与 `.agents/skills/`，部分环境或旧习惯仍兼容 `~/.codex/skills/`。
>
> **不支持 Skill 目录的工具**：可将 [`skills/project-hygiene/SKILL.md`](skills/project-hygiene/SKILL.md) 正文合并到项目的 `AGENTS.md`、`CLAUDE.md`、`.cursorrules` 或 `.cursor/rules/` 中。注意：并入规则文件后，正文可能随项目指令进入上下文，实际加载方式取决于客户端。

---

## 使用方式

安装后，支持自动发现的客户端可按描述按需加载（不保证每次自动触发），也可以显式点名触发；代码审查属常规启用，纯问答、低风险机械排版/文案微调及一次性脚本默认跳过，高风险改动（如鉴权/数据/配置）或关键审查建议显式点名：

- `使用 project-hygiene 规范开发这个功能`
- `按 project-hygiene 审查当前改动并输出交付自检与未验项`

## License

[MIT](LICENSE)
