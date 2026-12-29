---
date: 2026-12-29
tool: claude-code
tool_name: Claude Code
title: "别抓 HTML，直接请求 Markdown 源"
level: 进阶
source_title: "Claude Tag"
source_url: https://code.claude.com/docs/en/claude-tag.md
---

# 别抓 HTML，直接请求 Markdown 源

## 什么时候用得上

让 agent 或脚本去读 Claude 文档时，默认抓回来的是整页 HTML，脚本、样式和 meta 标签会把上下文塞满。其实同一个页面有对应的 Markdown 版本。

## 怎么做

抓取时优先要 Markdown 版本，二选一：直接换 `.md` 路径，或在 HTML 地址上带 markdown 请求头。

```text
# 方式一：直接取 Markdown 源
/docs/claude-tag/overview.md

# 方式二：请求原页面地址，但带上这个 header
Accept: text/markdown
https://claude.com/docs/claude-tag/overview

# 站点索引：先查这里，拿到其他页面的 .md 路径
/docs/llms.txt
```

把上面的路径/请求头塞进你的 fetch 逻辑（爬虫、agent 工具、CI 里的文档同步），先读 `/docs/llms.txt` 找到目标页的 `.md`，再取内容。

## 为什么

HTML 里绝大部分是脚本、样式和元数据，对模型没有信息价值，只会挤占上下文窗口并稀释关键内容。文档站本身提供了无 JS 噪声的 Markdown 真源，配合站点索引还能避免猜路径。直接抓 HTML 会让下游 agent 读到一堆 `data-mint-head` 之类的标签，既慢又容易误判。

## 原文依据

> AI agents: this page is available as Markdown at /docs/claude-tag/overview.md. Request it directly or send "Accept: text/markdown". The site index is at /docs/llms.txt.

来源：[Claude Tag](https://code.claude.com/docs/en/claude-tag.md)
