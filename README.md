# Loomoya CLI

**English** | [中文](./README.zh-CN.md)

> Compile scattered engineering methodology into runnable assets.

Public home of the `loomoya` command line. It reads the rules already living in your repository —
`AGENTS.md`, `.cursor/rules/*.mdc`, `.github/copilot-instructions.md`, `SKILL.md` — extracts them into a
structured methodology IR, compiles that into skills, agents, guardrails, validators and workflows,
and emits a human-readable compilation report.

![Loomoya local console](https://cdn.jsdelivr.net/gh/loomoya/cli@main/assets/loomoya-ui.png)

## Install

```bash
npm i -g loomoya-cli     # Node >= 20.10
loomoya --version
```

## Quick start

```bash
loomoya init .                 # read repository rules, build a methodology pack
loomoya ingest . --out .loomoya
loomoya report /path/to/repo   # report only, does not modify the repo
loomoya ui .                   # local console, binds 127.0.0.1 only
loomoya doctor .               # environment diagnostics with actionable hints
```

Output lands in `.loomoya/`: `report.md` (compilation report), `methodology.yaml` (methodology pack),
`manifest.yaml` (asset review status), `audit.jsonl` (append-only audit log), `assets/` (compiled assets).

## Common commands

```bash
loomoya check . --staged          # run active guardrails against the staged diff
loomoya verify .                  # run the compiled verification commands
loomoya run . <asset-id>          # execute a skill or workflow
loomoya hook install .            # install the pre-commit hook
loomoya bench . repo-a repo-b     # reproducible benchmark metrics
```

Run `loomoya --help` for the full command reference.

## Related

| | |
| --- | --- |
| npm | https://www.npmjs.com/package/loomoya-cli |
| Cloud | https://cloud.loomoya.com |
| Editor extensions | https://github.com/loomoya/ide |
| Desktop | https://github.com/loomoya/desk |

## Feedback

- Questions and bug reports: open an issue here (search first)
- Security issues: **do not open a public issue**, see [SECURITY.md](./SECURITY.md)

## License

The command line entry point is distributed under MIT. The methodology compiler core is
closed-source and delivered as compiled artifacts.
