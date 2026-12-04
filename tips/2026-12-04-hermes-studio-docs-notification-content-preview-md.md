---
date: 2026-12-04
tool: hermes-studio
tool_name: Hermes Studio
title: "显式设 0 关闭通知内容预览"
level: 进阶
source_title: "docs/notification-content-preview.md"
source_url: https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/notification-content-preview.md
---

# 显式设 0 关闭通知内容预览

## 什么时候用得上

隐私敏感的生产部署里，你不希望会话标题或回复摘要出现在推送网关、APNs 或锁屏上。需要在部署级显式关闭内容预览，避免默认开启导致内容外传。

## 怎么做

在部署环境把开关设为禁用值：

```
STUDIO_PUSH_CONTENT_PREVIEW=0
```

修改该环境值后重启 Studio 生效。

## 为什么

不显式设置时预览默认开启，会话标题和有界回复摘要会经推送网关与 APNs，可能出现在锁屏；显式设 0 会发送空 title/body 走通用网关回退。该开关是部署级，不是按用户同意控制，也不能当作敏感数据过滤器。

## 原文依据

> Preview is enabled by default when `STUDIO_PUSH_CONTENT_PREVIEW` is unset; `1` explicitly enables it, and `0` disables it and sends blank title/body for generic gateway fallback.

来源：[docs/notification-content-preview.md](https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/notification-content-preview.md)
