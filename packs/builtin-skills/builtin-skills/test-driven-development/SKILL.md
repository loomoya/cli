---
name: test-driven-development
description: 实现新功能或修 bug 时先写失败测试，再写最小实现让它通过。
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
  - 给这个函数补测试
  - 用 TDD 实现这个功能
  - 先写个会失败的测试
  - 修复后加一条回归测试
---

# Test-Driven Development

**铁律：没有失败的测试，就不写生产代码。**

## 循环

1. **红灯**：写一个最小测试，描述期望行为；只测一件事，名字说清行为。
2. **确认失败**：运行测试，确认它是「因为功能缺失」失败，而不是语法错误或环境问题。
3. **绿灯**：写刚好能通过的最少代码，不提前扩展。
4. **确认通过**：运行该测试，同时跑项目测试命令，确保没有破坏其它测试。
5. **重构**：只有全绿之后才清理重复、改名字、抽公共逻辑，且不新增行为。
6. **重复**：为下一个行为写新的失败测试。

## 测试质量

一个测试只验证一个行为；名字要能说明「什么场景下期望什么」。
断言针对真实行为，不针对 mock 的调用次数。
优先用真实输入，除非外部依赖不可控才用替身。

## 红线

禁止先写实现再补测试。
禁止测试一写完就直接通过却不确认它先失败过。
禁止在红灯状态下开始重构或添加无关功能。
