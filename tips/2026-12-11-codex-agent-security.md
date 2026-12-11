---
date: 2026-12-11
tool: codex
tool_name: Codex CLI
title: "开启管理员专用域名白名单"
level: 专家
source_title: "Agent Security"
source_url: https://learn.chatgpt.com/docs/enterprise/agent-security.md
---

# 开启管理员专用域名白名单

## 什么时候用得上

组织只允许通过托管代理访问少量域名，但担心普通用户配置或逐域审批绕过管理员白名单。此时需要在 Agent Security 策略中收紧域名白名单。

## 怎么做

1. 在 `Admin Console > Agent Security` 选择策略，按需进入 `Global`、`Local` 或 `Codex Cloud`。
2. 打开 `Requirements`，开启 `Manage Networking`，为域名选择 `Allow` 或 `Deny`；若普通用户配置和 per-domain approvals 不得扩展 managed proxy allowlist，则开启管理员专用开关：
```text
Admin Console > Agent Security
Requirements
Manage Networking
Allow
Deny
Only allow domains added by admins
```
3. 按页面提示检查 effective settings 和继承结果。

## 为什么

不开启该开关时，普通用户配置和逐域审批可能扩展 managed proxy allowlist，削弱管理员设定的网络边界。开启后，白名单只能由管理员添加的域名构成，更适合需要严格管控代理出站的场景。

## 原文依据

> Turn on **Only allow domains added by admins** if ordinary user configuration and per-domain approvals must not expand the managed proxy allowlist.

来源：[Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security.md)
