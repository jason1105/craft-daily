---
date: 2026-12-02
tool: codex
tool_name: Codex CLI
title: "Auto-review 需显式指定审查器"
level: 进阶
source_title: "Auto-review"
source_url: https://learn.chatgpt.com/docs/sandboxing/auto-review.md
---

# Auto-review 需显式指定审查器

## 什么时候用得上

你已把 approval_policy 调成 on-request，期望需要审批的动作交给 reviewer 自动判断，但每次仍停下来等人批准。

## 怎么做

在本地 `config.toml` 中同时设置交互式审批策略和 reviewer：
```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
```
只改 `approval_policy` 不会选中 reviewer。

## 为什么

原文明确单独改 approval policy 不会选择 reviewer；不显式配置 approvals_reviewer，审批请求不会路由给独立 reviewer，仍会停下来等人。

## 原文依据

> Changing the approval policy
alone doesn't select the reviewer.

来源：[Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review.md)
