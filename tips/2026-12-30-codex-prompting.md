---
date: 2026-12-30
tool: codex
tool_name: Codex CLI
title: "Enter 改当前轮，Tab 排队下一轮"
level: 进阶
source_title: "Prompting"
source_url: https://learn.chatgpt.com/docs/prompting.md
---

# Enter 改当前轮，Tab 排队下一轮

## 什么时候用得上

Codex CLI 正在执行一个较长的任务，你中途发现方向要调整，或手里有一条只应在当前工作结束后才执行的后续指令。你需要在不打断当前 turn、也不浪费它的前提下，决定哪条消息立刻生效、哪条留到下一轮。

## 怎么做

Codex 正在工作时不要等它跑完——直接在 composer 里敲入新消息，用按键决定这条消息的去向：

```text
# Codex CLI，Codex 正在工作时
输入新消息后按 Enter  → Steer：注入当前 run，立刻生效（改方向 / 补缺失细节 / 补充新信息）
输入新消息后按 Tab    → Queue：存到下一个 run 再执行（等当前工作完成后的 follow-up）
```

按 Tab 排队的消息会保留在待发送位置，可在真正发出前调整顺序。具体按键以 interactive shortcuts 一节为准。

## 为什么

默认做法是等 Codex 跑完再补消息，但这一轮可能已经沿着错误方向产出了大量内容，需要返工。Steer 让你在不重启当前 run 的前提下立刻纠正或补信息，Queue 则避免后续指令被提前执行、打乱当前任务的顺序，两者共用同一个输入框，成本只差一个键。

## 原文依据

> In Codex CLI, press <kbd>Enter</kbd> while Codex is working to steer the current
turn, or press <kbd>Tab</kbd> to queue the message for the next turn.

来源：[Prompting](https://learn.chatgpt.com/docs/prompting.md)
