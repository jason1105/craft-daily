---
date: 2026-12-31
tool: hermes-studio
tool_name: Hermes Studio
title: "blur 设 0 会连饱和度一起禁用"
level: 专家
source_title: "docs/theme-customization.md"
source_url: https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/theme-customization.md
---

# blur 设 0 会连饱和度一起禁用

## 什么时候用得上

你想让某个区域的壁纸表面保留背景色和透明度，但不要毛玻璃效果时。直接删掉 blur 会回落到 wallpaper 的 glass 默认值，反而关不掉。

## 怎么做

在主题配置的 `appearance` 对象里给目标区域显式设置 `blur: 0`：

```json
{
  "appearance": {
    "chrome": {
      "blur": 0
    }
  }
}
```

如果要对全部八个区域统一关闭，把同样的 `blur: 0` 放到 `global` 下；需要保留毛玻璃的区域再单独覆盖 `blur`。

## 为什么

`0` 是有效的显式值，会禁用该区域的整个 backdrop filter，包括 saturation。缺失或重置 `blur` 只会继承，最终仍会落回 wallpaper 的 glass 默认值；这样才能只保留背景色/透明度而不做背景过滤。

## 原文依据

> An explicit blur of zero disables the region's entire backdrop filter, including saturation. A global zero applies to all eight regions unless a region sets a positive blur. Missing/reset blur inherits as usual, including the wallpaper's glass defaults.

来源：[docs/theme-customization.md](https://github.com/EKKOLearnAI/hermes-studio/blob/main/docs/theme-customization.md)
