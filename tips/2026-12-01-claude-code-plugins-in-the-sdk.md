---
date: 2026-12-01
tool: claude-code
tool_name: Claude Code
title: "TypeScript 会话内热加插件目录"
level: 专家
source_title: "Plugins in the SDK"
source_url: https://code.claude.com/docs/en/agent-sdk/plugins.md
---

# TypeScript 会话内热加插件目录

## 什么时候用得上

长会话 agent 已经启动并积累了上下文，临时需要挂载另一个本地插件目录，又不想重建 session。

## 怎么做

在 `query()` 返回的 TypeScript `Query` 对象 `q` 上调用 `reloadPlugins()`，用 `addPlugins` 传入绝对路径（需 TypeScript Agent SDK v0.3.301 或更高）：

```typescript
const result = await q.reloadPlugins({
  addPlugins: [{ type: "local", path: "/home/user/plugins/another-plugin" }]
});

console.log(result.plugins.map((plugin) => plugin.path));
```

打印结果包含该路径才说明已加载；缺失时检查版本、路径是否为绝对路径及插件根目录结构。

## 为什么

这样无需重启会话即可把新插件的 skills、commands、agents、hooks 注入当前上下文，避免长任务重跑。若忽略 `addPlugins` 必须用绝对路径或 SDK 版本不足 v0.3.301，`reloadPlugins()` 可能不会加载目标目录。

## 原文依据

> In the TypeScript SDK, call [`reloadPlugins()`](https://code.claude.com/docs/en/agent-sdk/typescript#load-more-plugin-folders-with-addplugins) on the `Query` object that `query()` returned, and list the plugin directory in that call's `addPlugins` option.

来源：[Plugins in the SDK](https://code.claude.com/docs/en/agent-sdk/plugins.md)
