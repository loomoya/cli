---
name: verification-before-completion
description: Before claiming a task is done, run the checks and list what they actually returned; a check that was never executed cannot count as passing.
aliases:
  - 验收
  - 完成前验证
  - 交付检查
  - verify before done
  - 自检
domains:
  - engineering
  - quality
intents:
  - verify_before_done
  - run_checks
  - final_review
  - summarize_changes
tags:
  - verify
  - test
  - typecheck
  - lint
examples:
  - is this change finished
  - 这个改完了吗
  - run the checks for me
  - 帮我跑一遍检查
  - self-check before committing
  - 提交前自检一下
---

# Verification Before Completion

**Iron rule: a check that was never executed must not appear as "passing" in any summary.**

## Checklist before saying done

1. Run the project test command and record the actual output.
2. Run the typecheck or build command and record the actual output.
3. If external behaviour changed, confirm the docs or comments were updated with it.
4. Write **the command and its actual result** for every check into the summary — not just "verified".

## Report honestly

If a check failed, report the failure and say whether this change caused it or it was already there.
If a check was not run, write "not run" — do not leave a blank that reads as a pass.
If a conclusion is uncertain, label it uncertain instead of hiding it behind a confident tone.

## Red lines

Do not present "I tried it by hand earlier" as an automated check passing.
Do not omit failing items from the summary.
Do not replace an actual run with "should be fine".
