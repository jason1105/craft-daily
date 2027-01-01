---
date: 2027-01-01
tool: claude-code
tool_name: Claude Code
title: "关闭 SSH 会话要在每个来源都写 []"
level: 专家
source_title: "Manage SSH sessions for your organization"
source_url: https://code.claude.com/docs/en/desktop-ssh-admin.md
---

# 关闭 SSH 会话要在每个来源都写 []

## 什么时候用得上

你已经通过 server-managed settings 统一向组织下发 SSH 主机白名单，或想彻底关掉 Desktop 的 SSH 会话，但离线的笔记本或尚未拿到组织设置的机器，用户仍能从 Desktop 连上任意主机。

## 怎么做

把允许列表（要彻底关闭 SSH 就写空数组 `[]`）同时写入 server-managed settings 和每台电脑本地的 managed settings，不要只配其中一处。

没有 Claude Code 的 MDM 策略时，直接写 managed settings 文件，例如 macOS 上的 `/Library/Application Support/ClaudeCode/managed-settings.json`：

```json
{
  "sshHostAllowlist": []
}
```

有 MDM 策略时写到策略里：macOS 是 `com.anthropic.claudecode` managed preferences domain，Windows 是 `HKLM\SOFTWARE\Policies\ClaudeCode` 注册表键。同一台机器上只要 MDM 策略里设了任意 policy key，Desktop 默认会忽略 managed settings 文件里的 SSH 设置 key，因此这类 key 必须写进策略。

## 为什么

允许列表只在 server-managed settings 时，机器拿不到组织设置就可能放行任意主机，等于留了一个离线窗口。另一方面，把 key 留在 managed settings 文件里而 MDM 策略又设了别的 policy key，SSH 设置会被静默忽略，排查起来很难看出问题出在来源合并规则。

## 原文依据

> If you set the list only in server-managed settings, Desktop can allow any host while it doesn't have your organization's settings, so set the same list on each computer.

来源：[Manage SSH sessions for your organization](https://code.claude.com/docs/en/desktop-ssh-admin.md)
