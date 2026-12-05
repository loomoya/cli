# Loomoya CLI

[English](./README.md) | **中文**

> 把散落的工程方法论编译成可运行的资产。

`loomoya` 命令行的公开入口。它读进仓库里已有的规范 —— `AGENTS.md`、`.cursor/rules/*.mdc`、
`.github/copilot-instructions.md`、`SKILL.md` —— 抽取成结构化的方法论中间表示，再编译成技能、
代理、护栏、验证器与流程，并输出一份面向人的编译报告。

![Loomoya 本地控制台](https://cdn.jsdelivr.net/gh/loomoya/cli@main/assets/loomoya-ui.png)

## 安装

```bash
npm i -g loomoya-cli     # 需要 Node >= 20.10
loomoya --version
```

## 快速开始

```bash
loomoya init .                 # 读取仓库规范，生成方法论包
loomoya ingest . --out .loomoya
loomoya report /path/to/repo   # 只出报告，不改仓库
loomoya ui .                   # 本地控制台，只绑 127.0.0.1
loomoya doctor .               # 环境诊断，每项给可操作提示
```

产物落在 `.loomoya/`：`report.md`（编译报告）、`methodology.yaml`（方法论包）、
`manifest.yaml`（资产评审状态）、`audit.jsonl`（只增不改的审计日志）、`assets/`（编译出的资产）。

## 常用命令

```bash
loomoya check . --staged          # 对暂存区跑 active 护栏
loomoya verify .                  # 跑编译出的验证命令
loomoya run . <asset-id>          # 执行技能或流程
loomoya hook install .            # 装 pre-commit 钩子
loomoya bench . repo-a repo-b     # 可复跑的基准指标
```

完整命令与参数以 `loomoya --help` 为准。

## 本仓库结构

> ⚠️ **本仓库只包含编译后的 bundle 产物**（闭源分发的开源侧）。源码在 private 仓库；
> npm 包从这里发布。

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
| `loomoya/desk` | Electron 桌面壳 |
| `loomoya/skill-registry` | 实践包的机器可读目录 |

## 反馈

- 问题与建议：在本仓库开 Issue（请先搜索是否已有相同问题）
- 安全问题：**不要开公开 Issue**，见 [SECURITY.md](./SECURITY.md)

## License

命令行入口以 MIT 分发。方法论编译器内核为闭源产品，以编译产物交付。
