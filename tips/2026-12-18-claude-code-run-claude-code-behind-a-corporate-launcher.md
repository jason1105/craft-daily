---
date: 2026-12-18
tool: claude-code
tool_name: Claude Code
title: "企业启动器要写进 settings 的 env"
level: 进阶
source_title: "Run Claude Code behind a corporate launcher"
source_url: https://code.claude.com/docs/en/corporate-launcher.md
---

# 企业启动器要写进 settings 的 env

## 什么时候用得上

公司要求所有进程必须经过强制启动器，以注入凭据或施加网络控制；但后台服务由 Claude Code 按需拉起，不会读取 shell profile。只在 shell 里 export，后台服务和它托管的会话仍会裸跑。

## 怎么做

先创建可执行的启动器，脚本必须以 `exec "$@"` 结尾，用 Claude Code 命令替换自身：
```sh
#!/bin/sh
# Your organization's setup: enter the sandbox, apply
# network controls, or inject credentials.
exec "$@"
```
设为可执行：
```sh
chmod +x /opt/corp/launcher
```
然后把变量写进 `~/.claude/settings.json` 的 `env` 块，不要只靠 shell export：
```json
{
  "env": {
    "CLAUDE_CODE_PROCESS_WRAPPER": "/opt/corp/launcher"
  }
}
```
组织级部署时把同一 block 放进 managed settings；它会覆盖 `~/.claude/settings.json` 和 shell export。注意版本：变量需 v2.1.208+，`processWrapper` 需 v2.1.210+；Windows 上该变量会被忽略。

## 为什么

后台服务按需启动、生命周期长于当前 shell，且不会重读 shell profile，因此只有 settings 文件里的 env 能确保它继承启动器配置。改用 managed settings 还能防止用户把自启动进程指向别处；否则 PATH 上的 claude 包装脚本根本覆盖不到后台服务。

## 原文依据

> Set the variable in the `env` block of a settings file so the detached background service inherits it. A shell `export` isn't enough: the background service starts on demand, outlives your shell, and never re-reads shell profiles.

来源：[Run Claude Code behind a corporate launcher](https://code.claude.com/docs/en/corporate-launcher.md)
