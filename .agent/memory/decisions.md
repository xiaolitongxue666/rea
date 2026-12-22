# Project Memory (Compact)

1) **记忆真源** — 决策与例外只写本文件（≤25 条）。上游规则仍以根 `AGENTS.md` 为准。
2) **本地 fork** — origin `xiaolitongxue666/rea`，gitea `xiaolitongxue/rea`。默认分支 `main`。
3) **本地-only** — CLI 与 MCP 共用工作流；保留 Evidence provenance 与 session 语义。
4) **失败关闭** — 范围/权限/副作用未决时不集成；目标执行类能力须维护者范围决定。
5) **Provider 权限** — Ghidra 临时库、不改字节；IDA 只读，不保存或关闭附着的 GUI 库。
6) **安装** — `rea setup` 先展示计划再批准；不代装 Ghidra/IDA/Homebrew/Node。
7) **技能源** — `.agents/skills/reverse-engineer-anything/`；生成的 `skills/` 不手改。
8) **Turborepo 块** — 根 `AGENTS.md` 末尾 `BEGIN:turborepo-agent-rules` 由 turbo 维护，不要删。
