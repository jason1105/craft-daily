---
date: 2026-12-24
tool: claude-code
tool_name: Claude Code
title: "自建runner切模型后端先查策略盲区"
level: 专家
source_title: "Self-hosted environments"
source_url: https://code.claude.com/docs/en/self-hosted-environments.md
---

# 自建runner切模型后端先查策略盲区

## 什么时候用得上

你正在把团队的自托管 runner 从默认 Anthropic API 改指向 Bedrock 或 Google Cloud 以便走自有云合同，准备上线时。此时若不清楚该配置的副作用，组织策略会在会话里静默失效。

## 怎么做

先读配置说明中对应小节，按它修改 runner 的模型推理后端：
```
https://code.claude.com/docs/en/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform
```
切换前明确两点代价：
1. 该 runner 上启动的会话收不到 claude.ai 的 server-managed settings 与组织策略。
2. 会话内容仍会发送给 Anthropic，只是推理请求走 Bedrock 或 Agent Platform。
如果团队依赖 claude.ai 下发的策略作统一管控，就不要在这类 runner 上启用该配置，或提前准备替代的策略下发手段。

## 为什么

很多人以为把推理切到 Bedrock/Agent Platform 就等于「数据不出 Anthropic、策略照旧」，实际两者都不成立：会话内容在两种配置下都会发给 Anthropic，而 claude.ai 的 server-managed settings 与组织策略到不了这些会话。不先确认这一点，策略会在上线后静默失效，排查成本很高。

## 原文依据

> Session content goes to Anthropic in both cases. On a runner configured this way, [server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md) and organization policies from claude.ai don't reach sessions.

来源：[Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments.md)
