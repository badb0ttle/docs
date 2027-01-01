---
title: Superpowers 驱动的 AI 开发工作流
icon: wand-magic-sparkles
order: 9
editLink: false
category:
  - 项目
  - AI
tag:
  - Superpowers
  - Brainstorming
  - TDD
  - Worktree
  - Code Review
---

# Superpowers 驱动的 AI 开发工作流

## 总结

用 Brainstorming 明确目标行为，用 Systematic Debugging 建立复现并定位异常，再用针对性测试验证修复。改动跨越多个模块时，可以用 Worktree 隔离工作区，在 PR 中记录可复现的验证结果和行为变化。

## 关键环节

### Brainstorming：先确认问题边界

先区分是简单修复、可行性验证还是架构调整；明确用户现象、成功标准、影响范围和不能改变的行为。对于 Type、过滤和最终展示这类敏感逻辑，先列出当前行为与目标行为，再决定是否需要改动。

### Systematic Debugging：沿证据链定位

先建立可复现路径，再检查首个异常节点、原始 payload 和日志。假设必须能被 Trace、指标或测试证伪，不用“看起来像”替代验证。

### TDD 与 Verification Before Completion

先写能暴露问题的 focused test，再实现最小修复；完成后运行对应测试、静态检查和构建，确认没有把候选集合、过滤原因或 action 改错。最终回复只报告实际执行过的验证，不把“代码看起来正确”当成通过。

### Worktree、PR 与 Review

涉及跨模块或高风险改动时使用隔离 worktree，避免污染当前工作区；按功能拆分提交，提交前检查 diff、无关改动和行为变化，再通过 PR 与 Review 获取反馈。小修改则保持范围聚焦，不为了流程而增加额外分支。

## Skill 的组合方式

不同 Skill 解决不同阶段的问题：

```text
需求不清 → brainstorming
复杂问题 → writing-plans
出现异常 → systematic-debugging
需要实现 → TDD / 专项 Skill
准备交付 → verification-before-completion
```

## 记录验证结果

在 PR 或联调记录中写明复现条件、Trace 或日志中的关键字段，以及修改前后的实际行为。附上执行过的测试和结果，并标明仍需补充验证的路径。
