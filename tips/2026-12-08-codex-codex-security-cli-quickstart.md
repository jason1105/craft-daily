---
date: 2026-12-08
tool: codex
tool_name: Codex CLI
title: "离线导出已保存威胁模型"
level: 进阶
source_title: "Codex Security CLI quickstart"
source_url: https://learn.chatgpt.com/docs/security/cli.md
---

# 离线导出已保存威胁模型

## 什么时候用得上

Standard、Deep 或 Diff 扫描完成后，需要把已保存的威胁模型导出成 Markdown 用于分享或归档，但不想重新登录或触发新的模型调用。

## 怎么做

沿用扫描时设置的 `$SCAN_DIR`，直接导出已保存的威胁模型：

```bash
SCAN_DIR=/path/outside/repository/codex-security-results
npx @openai/codex-security export "$SCAN_DIR" --artifact threat-model --output "$SCAN_DIR/exports/threatmodel.md"
```

若该次扫描没有保存威胁模型，`export` 会返回错误。

## 为什么

该命令复用扫描结果中已保存的威胁模型，不登录、不发起新的模型调用，适合分享、归档和离线处理；若重新跑扫描，则会重新认证并产生模型调用。

## 原文依据

> Export it as Markdown without signing in or making another model call:

来源：[Codex Security CLI quickstart](https://learn.chatgpt.com/docs/security/cli.md)
