---
date: 2026-12-21
tool: codex
tool_name: Codex CLI
title: "用 --strict-config 揪出未知键"
level: 进阶
source_title: "Developer settings"
source_url: https://learn.chatgpt.com/docs/developer-settings.md
---

# 用 --strict-config 揪出未知键

## 什么时候用得上

你改了 `config.toml`，但 Codex 行为没有变化，怀疑某个键拼错或已失效。需要让无法识别的键直接报错，而不是被静默忽略。

## 怎么做

启动 Codex 时带上严格配置开关：

```bash
codex --strict-config
```

如果 `config.toml` 中存在无法识别的键，Codex 会将其视为错误。

## 为什么

默认情况下，未识别的 `config.toml` 键会被忽略，拼写错误或过时配置可能长期不生效却难以察觉。严格模式把这类问题立即暴露，减少配置排障时间。

## 原文依据

> Start Codex with `--strict-config` to treat unrecognized `config.toml` keys as errors instead of ignoring them.

来源：[Developer settings](https://learn.chatgpt.com/docs/developer-settings.md)
