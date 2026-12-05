# Loomoya CLI

**English** | [简体中文](./README.zh-CN.md)

> Compile scattered engineering methodology into runnable assets.

The public entry point for the `loomoya` CLI. It reads the conventions already
living in your repository — `AGENTS.md`, `.cursor/rules/*.mdc`,
`.github/copilot-instructions.md`, `SKILL.md` — extracts them into a structured
methodology IR, then compiles skills, agents, guardrails, verifiers and flows,
and produces a human-readable compile report.

![Loomoya local console](https://cdn.jsdelivr.net/gh/loomoya/cli@main/assets/loomoya-ui.png)

## Install

```bash
npm i -g loomoya-cli     # needs Node >= 20.10
loomoya --version
```

## Quick start

```bash
loomoya init .                 # read repo conventions, generate a methodology pack
loomoya ingest . --out .loomoya
loomoya report /path/to/repo   # report only, never touches the repo
loomoya ui .                   # local console, binds to 127.0.0.1 only
loomoya doctor .               # environment diagnostics with actionable hints
```

Artifacts land in `.loomoya/`: `report.md` (compile report),
`methodology.yaml` (methodology pack), `manifest.yaml` (asset review state),
`audit.jsonl` (append-only audit log), and `assets/` (compiled assets).

## Common commands

```bash
loomoya check . --staged          # run active guardrails against the staged diff
loomoya verify .                  # run compiled verification commands
loomoya run . <asset-id>          # execute a skill or flow
loomoya hook install .            # install a pre-commit hook
loomoya bench . repo-a repo-b     # reproducible benchmark metrics
```

See `loomoya --help` for the full command surface.

## Repository layout

> ⚠️ **This repository contains only the compiled bundle** — the open-source
> side of a closed-source product. The source lives in a private repository;
> the npm package is published from here.

```
.
├── dist/
│   ├── cli/index.js       # bundle artifact (single file, minified)
│   └── contract.json      # public contract (LSP command table + bundled model metadata)
├── packs/                 # factory methodology packs shipped with the CLI
└── package.json           # publish metadata (license=MIT, bin → dist/cli/index.js)
```

## Dual licensing

- **Bundle artifact + factory packs (everything in this repo)**: MIT License (see LICENSE)
- **CLI source**: proprietary; distributed only as compiled artifacts

```
prose methodology  →  source (private repo wjzhb/loomoya-cli)  →  esbuild bundle  →  this repo / npm (bundle, MIT)
```

## Related repositories

| Repository | Contents |
|---|---|
| `loomoya/ide` | Desktop IDE (macOS DMG / Windows ZIP) |
| `loomoya/plugins` | VS Code / JetBrains editor extensions |
| `loomoya/cloud` | Cloud service (`cloud.loomoya.com`) |
| `loomoya/desk` | Electron desktop shell |
| `loomoya/skill-registry` | Machine-readable catalog of practice packs |

## Feedback

- Questions and ideas: open an Issue in this repository (please search first)
- Security: **do not open a public Issue** — see [SECURITY.md](./SECURITY.md)

## License

The CLI entry point is distributed under MIT. The methodology compiler core is a
closed-source product delivered as compiled artifacts.
