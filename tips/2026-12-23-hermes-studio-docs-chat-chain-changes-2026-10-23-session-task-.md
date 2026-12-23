---
date: 2026-12-23
tool: hermes-studio
tool_name: Hermes Studio
title: "任务列表 100 条上限不是删除"
level: 进阶
source_title: "docs/chat-chain-changes/2026-10-23-session-task-list.md"
source_url: https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/chat-chain-changes/2026-10-23-session-task-list.md
---

# 任务列表 100 条上限不是删除

## 什么时候用得上

你在排查“旧任务消失”，翻页到底仍看不到，怀疑历史被清理。实际上每个筛选列表有 100 条窗口，存储里的 goal 并未删除。

## 怎么做

调用端点核对当前分页窗口：
```
GET /api/studio/session-tasks
```
返回包含 `tasks`、`total`、`has_more`。当某个筛选列表翻到 100 条仍未找到旧任务时，不要判定任务被删；在聊天 URL 中用 `taskSearch` 或 `taskStatus` 缩小范围，筛选/分页状态由 `taskSearch`、`taskStatus`、`taskOrder`、`taskPage` 保存。

## 为什么

100 是每个筛选列表跨分页的窗口，不是删除操作；客户端和服务端都会按同一窗口计数/分页。误判为清理会掩盖问题，收紧筛选才能定位更早任务。

## 原文依据

> Each filtered list is capped at 100 tasks across pagination. Both clients clamp older server responses too; repository counts and page bounds enforce the same window without deleting stored goals.

来源：[docs/chat-chain-changes/2026-10-23-session-task-list.md](https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/chat-chain-changes/2026-10-23-session-task-list.md)
