---
date: 2026-12-10
tool: claude-code
tool_name: Claude Code
title: "用 /batch 把大改动拆成隔离子代理"
level: 进阶
source_title: "Run agents in parallel"
source_url: https://code.claude.com/docs/en/agents.md
---

# 用 /batch 把大改动拆成隔离子代理

## 什么时候用得上

你要推进一个会触及大量文件的大改动，既不想手动派发多个会话，又担心并行编辑互相踩文件。

## 怎么做

在 Claude Code 会话中执行：
```
/batch
```
它会将一个大改动拆成 5 到 30 个 worktree-isolated subagents。随后用：
```
/tasks
```
查看当前会话后台任务，可检查、附着或停止；已完成的 subagent 也会列出。

## 为什么

/batch 是 subagents 与 worktrees 的打包用法，每个子代理在独立 worktree 中改文件，减少并行编辑冲突。手动开多个会话则需要你自己隔离 checkout 并逐个跟踪状态。

## 原文依据

> * [`/batch`](https://code.claude.com/docs/en/commands) is a [skill](https://code.claude.com/docs/en/skills.md) that has Claude split one large change into 5 to 30 worktree-isolated subagents. It's a packaged use of subagents and worktrees, not a separate coordination style.

来源：[Run agents in parallel](https://code.claude.com/docs/en/agents.md)
