---
date: 2026-12-09
tool: hermes-studio
tool_name: Hermes Studio
title: "连接级静音：LAN/云分别设"
level: 进阶
source_title: "docs/run-push-registration.md"
source_url: https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/run-push-registration.md
---

# 连接级静音：LAN/云分别设

## 什么时候用得上

你在 Device Connections 想临时静音一台手机，却发现另一条 LAN 连接仍在推送。别删注册，按连接行分别 PATCH 该连接的 Push 开关即可。

## 怎么做

```http
PATCH /api/studio/app-connections/:id/push
{push_enabled:boolean}
```
对 `LAN` 与 `cloud` 连接行分别执行；`:id` 用对应连接 ID，`boolean` 设为禁用或启用值。只有 connection owner 与 super-admin 可改。

## 为什么

禁用后只跳过该连接的 APNs delivery 和 notification observer events/snapshots，其他设备与普通 chat streams 不受影响；Device registration is retained，重新启用可恢复未来通知而无需 reconnect。LAN 与 cloud 连接行的偏好彼此独立，漏设另一条仍会推送。

## 原文依据

> `PATCH /api/studio/app-connections/:id/push` with `{push_enabled:boolean}`.

来源：[docs/run-push-registration.md](https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/run-push-registration.md)
