---
date: 2026-12-17
tool: hermes-studio
tool_name: Hermes Studio
title: "DSH 与其他 ACP 分开设超时"
level: 进阶
source_title: "docs/chat-chain-changes/2026-11-01-acp-timeouts.md"
source_url: https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/chat-chain-changes/2026-11-01-acp-timeouts.md
---

# DSH 与其他 ACP 分开设超时

## 什么时候用得上

健康的 ACP agent 启动超过 Studio 固定等待时，需要分别放宽 DSH 与其他原生 ACP 控制请求，并单独控制模型发现子进程的总时限。多环境部署时还要确认覆盖值作用于 Studio 服务器本身。

## 怎么做

在 Studio 服务器的 `process.env` 中设置三个变量（单位毫秒，正整数）：
```
EKKO_STUDIO_DSH_ACP_TIMEOUT_MS=120000
EKKO_STUDIO_ACP_TIMEOUT_MS=90000
EKKO_STUDIO_AGENT_MODEL_DISCOVERY_TIMEOUT_MS=30000
```
注意这些值从 Studio 服务器进程读取，与 subprocess/profile env 无关；若使用旧 `HERMES_*` alias，新变量无效或为空时不会屏蔽有效的旧值。显式 discovery `host.timeoutMs` 仍优先于上述两个名字。修改后按 README 与 Docker guide 的说明重启/重建。

## 为什么

固定等待会把健康但较慢的 ACP agent 误判为超时；拆成三个环境变量后，可按 DSH、其他原生 ACP 控制请求和总发现 deadline 分别调优。只配子进程环境不会生效，且忽略新旧名字的优先级会掩盖真实取值。

## 原文依据

> `EKKO_STUDIO_DSH_ACP_TIMEOUT_MS` and `EKKO_STUDIO_ACP_TIMEOUT_MS` configure DSH and
other native ACP control requests independently, retaining the 60-second defaults.

来源：[docs/chat-chain-changes/2026-11-01-acp-timeouts.md](https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/chat-chain-changes/2026-11-01-acp-timeouts.md)
