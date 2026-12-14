---
date: 2026-12-14
tool: hermes-studio
tool_name: Hermes Studio
title: "升级后必须重启 bridge 并重试失败会话"
level: 进阶
source_title: "docs/chat-chain-changes/2026-09-27-hermes-runtime-bootstrap.md"
source_url: https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/chat-chain-changes/2026-09-27-hermes-runtime-bootstrap.md
---

# 升级后必须重启 bridge 并重试失败会话

## 什么时候用得上

刚部署 Hermes 0.21.5 兼容修复，或升级 Hermes 后首个聊天请求报 `worker closed without a response` / connection refused。旧 bridge 进程可能仍按旧启动路径运行，已失败的会话也不会自动恢复。

## 怎么做

部署包含该修复的 Studio 后，先跑项目校验与构建，再重启所有已安装的 Studio bridge 进程，最后重试此前失败的 chat turns：

```bash
npm run harness:check
npm run build
```

重启动作原文未给具体命令，关键是覆盖 installed Studio bridge processes，不要只重启 worker；无需做 profile/config migration，也不需要修改 Hermes 源码。

## 为什么

Hermes 0.21.5 会在 `hermes_bootstrap` 导入时将旧 virtualenv 解释器 re-exec 为受管 Python，而 re-exec 会关闭已有 socket；若 bridge 仍按旧启动路径运行，首个 context-estimation/chat 请求就会丢连接。只重启 worker 或只让用户重试而不重启 bridge，旧进程仍可能复现 `worker closed without a response`，失败会话也不会自行恢复。

## 原文依据

> Studio bridge processes must restart after deploying the fix.

来源：[docs/chat-chain-changes/2026-09-27-hermes-runtime-bootstrap.md](https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/chat-chain-changes/2026-09-27-hermes-runtime-bootstrap.md)
