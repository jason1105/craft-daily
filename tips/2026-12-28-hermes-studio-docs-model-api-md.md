---
date: 2026-12-28
tool: hermes-studio
tool_name: Hermes Studio
title: "把 budgetUsd 设为 0 暂停密钥"
level: 进阶
source_title: "docs/model-api.md"
source_url: https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/model-api.md
---

# 把 budgetUsd 设为 0 暂停密钥

## 什么时候用得上

某个客户端密钥要临时停用，但不想吊销后重发，也不愿丢掉已记录的 `spentUsd`。把它 `budgetUsd` 设为 0 即可暂停新请求，恢复时改回原上限或 `null`。

## 怎么做

对已有密钥调用 `PATCH /api/studio/models/api-keys/:id`，请求体用：
```json
{"name":"My client","models":["glm/glm-5.3"],"budgetUsd":0}
```
`PATCH` 仍必须同时带 `name` 和 `models`，不能只传 `budgetUsd`。恢复时把 `budgetUsd` 改回原上限或设为 `null`，并用管理响应里的 `spentUsd`、`unpricedRequests` 核对状态。

## 为什么

编辑名字、模型范围或预算会保留已记录支出和 secret，所以暂停无需重发密钥；吊销则直接阻断新请求。`budgetUsd` 不是预付费余额，改回上限即可恢复，且没有周期性重置。

## 原文依据

> Creation and editing accept `budgetUsd`: a number from 0 to 1,000,000 USD, or
`null` (also the default when omitted) for unlimited use. Zero pauses new model
requests. The UI defaults to unlimited. Each key exposes `budgetUsd`, `spentUsd`
and `unpricedRequests` in management responses. Editing its name, model scope or
budget preserves all recorded spending and its secret.

来源：[docs/model-api.md](https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/model-api.md)
