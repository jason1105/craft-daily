---
date: 2026-12-16
tool: codex
tool_name: Codex CLI
title: "先查策略优先级再开 Work Cloud 同步"
level: 专家
source_title: "Configuration Reference"
source_url: https://learn.chatgpt.com/docs/config-file/config-reference.md
---

# 先查策略优先级再开 Work Cloud 同步

## 什么时候用得上

你要开启 Local computer access with Work Cloud，团队已用 Global API/Terraform 管理策略，但某个环境想通过覆盖改审批、MCP 或插件控制。此时需要先确认成员的 effective policy 与策略优先级。

## 怎么做

先按从高到低的顺序核对策略，不要按“更具体”直觉写环境覆盖：
```text
OS-specific environment override → all-OS environment override → Global
```
然后把这些控制留在 Global，不要做成环境覆盖：
```text
allowed_approvals_reviewers
auto_review
guardian_policy_config
apps
mcp_servers
plugins
rules
```
`requirements.toml` 里支持某字段不代表 API 兼容，迁移后还要验证脚本与 Terraform 的分配和顺序。

## 为什么

环境覆盖不能改变 orchestrator 的审批/审查控制，把字段出现在 schema 里当成可逐环境编辑会踩坑。策略优先级压过“更具体”的直觉，低优先级即使更具体也会输；迁移后不验证脚本和 Terraform 可能悄悄改变分配与顺序。

## 原文依据

> Within a policy, the order from highest to lowest is OS-specific environment override → all-OS environment override → Global. A higher-priority policy wins even when a lower-priority policy is more specific.

来源：[Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference.md)
