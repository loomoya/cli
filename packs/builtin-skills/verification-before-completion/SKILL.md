---
name: verification-before-completion
description: 声称任务完成之前，先跑完验证并把结果列出来；没执行过的检查不能算通过。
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
  - 这个改完了吗
  - 帮我跑一遍检查
  - 提交前自检一下
  - 确认没有回归
---

# Verification Before Completion

**铁律：没有被执行过的检查，不能在任何总结里写成「通过」。**

## 完成前清单

1. 运行项目测试命令，记录实际输出。
2. 运行类型检查或构建命令，记录实际输出。
3. 如果改了对外行为，确认文档或注释同步更新。
4. 把每条检查的**命令 + 实际结果**写进总结，而不是只写「已验证」。

## 诚实汇报

检查失败就写失败，并写清是本次改动导致的还是原本就存在。
没跑的检查写「未执行」，不要留空让人误以为通过。
不确定的结论要标注不确定，不用肯定语气掩盖。

## 红线

禁止把「我之前手动试过」当成自动化检查通过。
禁止在总结里省略失败项。
禁止用「应该没问题」替代实际运行结果。
