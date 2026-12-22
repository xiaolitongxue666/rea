<!-- generated-from: .agent/rules/architecture.md -->

# 架构规则

- REA（Reverse Engineer Anything）是本地逆向工具，CLI 与 MCP 共用工作流。
- 依赖向内：domain 语义与契约 → provider adapters → 共享 application workflows → CLI/MCP adapters。引擎协议不得进入 domain/application。
- 组合变更见 `docs/architecture.mermaid`。进程监管复用 `src/process/`。
- 上游规则真源是根 `AGENTS.md`。决策只写 `.agent/memory/decisions.md`。
- 生成物：`docs/public/product-catalog.json`、`docs/verification/managed-conformance-*.json`、`skills/` 为忽略输出。技能源在 `.agents/skills/reverse-engineer-anything/`。

