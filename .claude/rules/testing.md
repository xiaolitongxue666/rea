<!-- generated-from: .agent/rules/testing.md -->

# 测试规范

- `npm ci` 安装锁定依赖。`npm run build:cached` 构建运行时与打包 skill。
- `npm run test:local -- PATH...` 源测试。`npm run test:focused -- PATH...` 需要产物的精确测试。
- `npm run check:fast`、`npm run docs:check`。完整本地门 `npm run check:pr` 可选。
- 测试优先真实公开 CLI/MCP 工作流。细节见 `docs/testing.md`。
- 本仓无 `node_modules` 时不要为验收去安装。

