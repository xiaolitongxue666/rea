<!-- generated-from: .agent/rules/security.md -->

# 安全约束

- 本地-only 逆向工具。区分 observation、derivation、inference、unknown；保留 Evidence provenance。
- 范围、权限、副作用或必要验证未决时，不得集成能力。涉及目标执行、注入、变异或保护恢复的新 provider，须先取得维护者范围决定。
- Ghidra 使用临时数据库，不改可执行字节、不控制 GUI。IDA 分析只读；不得保存或关闭已附着的 GUI 数据库。
- `rea setup` 须展示计划变更并在写文件或安装 Hopper 前取得批准。Ghidra 与 IDA 自备。
- 保留调用方选择的输入与本地证据。传输认证凭据与明确标记的敏感值须脱敏。不要仅因名称或文本模式推断秘密。
- 仓库不放二进制、provider 工程文档、凭据、`dist/`、`node_modules/`。

