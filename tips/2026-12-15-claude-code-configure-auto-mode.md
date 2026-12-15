---
date: 2026-12-15
tool: claude-code
tool_name: Claude Code
title: "项目级 autoMode 配置会被静默忽略"
level: 进阶
source_title: "Configure auto mode"
source_url: https://code.claude.com/docs/en/auto-mode-config.md
---

# 项目级 autoMode 配置会被静默忽略

## 什么时候用得上

你在仓库的 `.claude/settings.local.json` 里加了 `autoMode`，想让 classifier 信任公司仓库与团队 bucket，结果它仍只信任工作目录和当前 repo 的 remote。或者你把组织策略写在 `soft_deny`，却不知道开发者个人的 `allow` 能覆盖它。

## 怎么做

1. 把 `autoMode` 从 `.claude/settings.local.json` 移到 `~/.claude/settings.json`（个人）或 Managed settings（组织），classifier 不读项目里的这两个 settings 文件。
2. 用命令查看默认环境条目并生成可信仓库/桶/域名配置：
```bash
claude auto-mode defaults
```
会话内也可直接执行：
```text
/auto-mode-setup
```
3. 组织级硬边界不要靠 `soft_deny`，在 Managed settings 里用 `permissions.deny`（在 classifier 之前拦截）：
```json
{
  "permissions": {
    "deny": [
      "Bash(git push *)"
    ]
  }
}
```

## 为什么

项目级 settings 位于仓库目录，已检入的仓库或 build 步骤可能注入自己的 allow 规则，所以 classifier 直接不读；写在里面等于没配。组织 `soft_deny` 只是 classifier 内的软规则，开发者 `allow` 作为例外可以覆盖它；要不可绕过的边界，只能用 Managed settings 的 `permissions.deny`，它在 classifier 之前生效且无法被用户意图覆盖。

## 原文依据

> The classifier doesn't read `autoMode` from project settings in `.claude/settings.json` or `.claude/settings.local.json`. Both files live in the repo directory, so a checked-in repo or a build step could otherwise inject its own allow rules. Move any `autoMode` block in `.claude/settings.local.json` to `~/.claude/settings.json`.

来源：[Configure auto mode](https://code.claude.com/docs/en/auto-mode-config.md)
