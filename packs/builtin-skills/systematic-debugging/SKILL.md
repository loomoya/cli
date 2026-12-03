---
name: systematic-debugging
description: 遇到 bug、测试失败或异常行为时，先定位根因再动手修；禁止未查清原因就改代码。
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
  - 修这个 bug
  - 测试挂了帮我看看
  - 这个函数为什么返回 null
  - 线上偶发超时排查一下
---

# Systematic Debugging

**铁律：没有定位根因之前，不提修复方案。**

## 阶段一：收集证据

1. 完整读错误信息与堆栈，记下文件、行号、错误码。
2. 稳定复现：写清触发步骤；不能复现就继续收集数据，不要猜。
3. 检查最近变更：`git diff`、`git log -20`、依赖与配置改动。
4. 跨组件问题时，先在每个边界加日志确认数据在哪一层出错，再进入下一层。

## 阶段二：模式对比

1. 在仓库里找到能正常工作的类似实现。
2. 逐项列出「能跑」与「跑不通」的差异，不假设某项无关。
3. 确认依赖、配置与环境假设。

## 阶段三：单一假设

1. 只提出一个假设：「我认为 X 是根因，因为 Y」。
2. 用最小改动验证，一次只改一个变量。
3. 假设成立再进入修复；不成立就换新假设，不在旧改动上继续叠加。

## 阶段四：修复与验证

1. 先写一个能复现问题的失败测试。
2. 只做针对根因的最小修复。
3. 运行项目测试命令确认修复且无回归。

## 红线

禁止在根因未定位时给出修复补丁。
禁止一次叠加多个修复尝试。
连续三次修复失败时，停下质疑架构，不要继续试第四次。
