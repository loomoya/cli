---
name: test-driven-development
description: When adding a feature or fixing a bug, write a failing test first, then the smallest implementation that makes it pass.
aliases:
  - TDD
  - 测试驱动
  - 先写测试
  - red green refactor
  - 单元测试
domains:
  - engineering
  - testing
intents:
  - write_test
  - implement_feature
  - fix_bug_with_test
  - add_regression_test
tags:
  - tdd
  - test
  - refactor
  - regression
examples:
  - add tests for this function
  - 给这个函数补测试
  - implement this with TDD
  - 用 TDD 实现这个功能
  - write a test that fails first
  - 先写个会失败的测试
---

# Test-Driven Development

**Iron rule: no failing test, no production code.**

## The loop

1. **Red**: write the smallest test describing the expected behaviour. One behaviour per test; the name states what is expected in which scenario.
2. **Confirm it fails**: run the test and confirm it fails because the behaviour is missing — not because of a syntax error or a broken environment.
3. **Green**: write the least code that passes. Do not extend it in advance.
4. **Confirm it passes**: run that test, then the project test command, to make sure nothing else broke.
5. **Refactor**: only once everything is green, remove duplication, rename, extract shared logic — without adding behaviour.
6. **Repeat**: write a new failing test for the next behaviour.

## Test quality

One test verifies one behaviour, and its name states the scenario and the expectation.
Assert on real behaviour, not on how many times a mock was called.
Prefer real inputs; use a stand-in only when an external dependency cannot be controlled.

## Red lines

Do not write the implementation first and backfill tests.
Do not accept a test that passes on the first run without confirming it failed before.
Do not refactor or add unrelated features while red.
