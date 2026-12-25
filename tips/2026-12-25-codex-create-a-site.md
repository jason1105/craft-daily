---
date: 2026-12-25
tool: codex
tool_name: Codex CLI
title: "Sites 权限别靠藏按钮，要服务端校验"
level: 进阶
source_title: "Create a site"
source_url: https://learn.chatgpt.com/docs/sites/creating-a-site.md
---

# Sites 权限别靠藏按钮，要服务端校验

## 什么时候用得上

你正在做一个需要按人隔离记录的内部站点，界面上只对管理员显示更新状态的按钮。上线前需要确认普通账号实际能读改哪些记录，而不是只看按钮有没有藏好。

## 怎么做

直接给 ChatGPT or Codex 发这条约束：

```text
For shared or personal records, ask for access rules enforced on the server.
```

再要求按账号验证持久化和隔离：

```text
Check that updates stay saved after reload, and use separate accounts to confirm each person's access.
```

别把 `Hiding a button doesn't protect the underlying record.` 当口号——隐藏按钮只是界面动作，底层记录仍需要受保护。

## 为什么

隐藏按钮只能改变界面呈现，不能保护底层记录，权限必须在服务端强制执行。上线前用独立账号验证各自能读改什么，并确认刷新后更新仍然保存，才能提前暴露越权和数据丢失问题。

## 原文依据

> Hiding a button doesn't protect the underlying record.

来源：[Create a site](https://learn.chatgpt.com/docs/sites/creating-a-site.md)
