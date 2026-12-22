<!-- generated-from: .agent/rules/coding.md -->

# 编码规范

- 工具链钉在 `.nvmrc` 与 `package.json#packageManager`。
- 边界未知值用 tagged error 与 `Result` 解析。身份与查找值和展示格式分开。
- 配置变更须 additive、idempotent，并先备份。安装器不得顺带安装或升级无关软件。
- Conventional Commits。完整上游约定见根 `AGENTS.md` 与 `CONTRIBUTING.md`。

