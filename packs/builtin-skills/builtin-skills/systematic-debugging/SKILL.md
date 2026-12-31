---
name: systematic-debugging
description: When something breaks — a bug report, a failing test, unexpected behaviour — find the root cause before touching code; never change code you have not explained.
aliases:
  - 调试
  - 排错
  - debug
  - troubleshooting
  - bugfix
  - 定位问题
domains:
  - engineering
  - debugging
intents:
  - fix_bug
  - investigate_failure
  - analyze_error
  - reproduce_issue
tags:
  - debug
  - root-cause
  - test
  - regression
examples:
  - fix this bug
  - 修这个 bug
  - the tests are failing, take a look
  - 测试挂了帮我看看
  - why does this function return null
  - 线上偶发超时排查一下
---

# Systematic Debugging

**Iron rule: no root cause, no fix proposal.**

## Phase 1 — Collect evidence

1. Read the error message and stack trace in full. Write down file, line and error code.
2. Reproduce it reliably: state the exact steps. If it will not reproduce, keep collecting data — do not guess.
3. Check recent changes: `git diff`, `git log -20`, dependency and config changes.
4. For cross-component problems, add a log at each boundary first to see which layer the data goes wrong in, then move inwards.

## Phase 2 — Compare with a working case

1. Find a similar implementation in the repository that works.
2. List the differences between "works" and "does not work" item by item. Do not assume any of them is irrelevant.
3. Confirm the dependency, configuration and environment assumptions.

## Phase 3 — One hypothesis at a time

1. State exactly one: "I believe X is the root cause, because Y".
2. Verify it with the smallest possible change — one variable at a time.
3. Only fix once the hypothesis holds. If it does not, form a new one instead of stacking more changes on the old attempt.

## Phase 4 — Fix and verify

1. First write a failing test that reproduces the problem.
2. Then the smallest fix that addresses the root cause.
3. Run the project test command to confirm the fix and rule out regressions.

## Red lines

Do not hand over a patch before the root cause is located.
Do not stack several speculative fixes in one attempt.
After three failed fixes, stop and question the architecture instead of trying a fourth.
