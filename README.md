# Loomoya CLI

> ⚠️ **本仓库只包含编译后的 bundle 产物**（闭源分发的开源侧）。源码在 private 仓库；
> npm 包从这里发布 —— 发布流程固化在 monorepo `.trae/skills/loomoya-release-sop/SKILL.md`。

`loomoya` 命令把散落在 `AGENTS.md` / `.cursor/rules/*.mdc` / `.github/instructions/*.md`
里的工程方法论编译成可运行资产（技能 / 代理 / 护栏 / 验证器 / 流程），产出一份编译报告。

## 安装

```bash
npm i -g loomoya-cli    # Node ≥ 20.10
```

## 本仓库结构

```
.
├── dist/
│   ├── cli/index.js       # bundle 产物（单文件、minified）
│   └── contract.json      # 对外契约（LSP 命令表 + 内置模型元数据）
├── packs/                 # 出厂方法论包（随 CLI 分发）
└── package.json           # 发布元数据（license=MIT，bin 指向 dist/cli/index.js）
```

## 双轨许可

- **bundle 产物 + 出厂包（本仓库所有文件）**：MIT License（见 LICENSE）
- **CLI 源码**：闭源，以闭源 License 分发编译产物

```
散文方法论  →  源码（private 仓库 wjzhb/loomoya-cli）  →  esbuild bundle  →  本仓库 / npm（bundle，MIT）
```

## 相关仓库

| 仓库 | 内容 |
|---|---|
| `loomoya/ide` | 桌面 IDE（macOS DMG / Windows ZIP） |
| `loomoya/plugins` | VS Code / JetBrains 编辑器扩展 |
| `loomoya/cloud` | 云端服务（`cloud.loomoya.com`） |
