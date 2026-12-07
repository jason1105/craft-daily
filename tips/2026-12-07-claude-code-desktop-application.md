---
date: 2026-12-07
tool: claude-code
tool_name: Claude Code
title: "项目权限模式被本地选择覆盖"
level: 专家
source_title: "Desktop application"
source_url: https://code.claude.com/docs/en/desktop.md
---

# 项目权限模式被本地选择覆盖

## 什么时候用得上

你给项目 `.claude/` 配了默认权限模式，但同文件夹新会话仍按你上次手动选的模式跑，项目默认像没生效。

## 怎么做

先确认项目 `.claude/` settings 里配置了 `permissions.defaultMode`；但本地会话手动选过的模式会按文件夹记住，并优先于项目设置。启动新会话后先看权限选择器，不要沿用上次选择。若需用户级默认，检查这些位置：
```
permissions.defaultMode
~/.claude/settings.json
.claude/
```

## 为什么

手动选择按文件夹持久化且优先级更高，会让项目 `.claude/` 的 `defaultMode` 失效；不检查选择器就会误以为项目配置生效。

## 原文依据

> A mode you pick in a local session is remembered per folder and outranks a `defaultMode` in the project's `.claude/` settings.

来源：[Desktop application](https://code.claude.com/docs/en/desktop.md)
