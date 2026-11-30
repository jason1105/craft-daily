---
date: 2026-11-30
tool: hermes-studio
tool_name: Hermes Studio
title: "只提交变更并带 revision 更新目标"
level: 专家
source_title: "docs/chat-chain-changes/2026-10-22-session-task-summaries.md"
source_url: https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/chat-chain-changes/2026-10-22-session-task-summaries.md
---

# 只提交变更并带 revision 更新目标

## 什么时候用得上

多轮对话里维护同一批 session goals 时，重试或并发写入很容易用旧快照覆盖别人刚做的更新。你需要只提交变更，并在冲突后重读再写。

## 怎么做

先读最新 revision，再只写 changed/new goals：
```http
# 1. 读：取最新 revision
POST /api/studio/session-tasks/list

# 2. 写：只发 changed/new goals，并带上一步返回的 revision
POST /api/studio/session-tasks/update
```
省略的 goal 会保留；遇到 revision conflict 就重新 list 后再 update。把 goal 标为 completed 时，必须带 `completion_evidence`。

## 为什么

这样能避免整批写回时误删未变更目标，也避免用陈旧 revision 覆盖并发更新。冲突后重读再写，比盲目重试更安全；completed 缺少 completion_evidence 不满足写入要求。

## 原文依据

> Writes send only changed/new goals, with the revision from the latest read or

来源：[docs/chat-chain-changes/2026-10-22-session-task-summaries.md](https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/chat-chain-changes/2026-10-22-session-task-summaries.md)
