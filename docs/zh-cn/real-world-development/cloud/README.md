---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot cloud 智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud 智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可让 GitHub Copilot 在云端异步工作。你在 GitHub 上分配任务，cloud 智能体会在后台处理：探索存储库、修改代码并创建拉取请求，而你可以继续处理其他事务。

在这些练习中，你将添加 cloud 智能体遵循的自定义指令，然后分配一个 GitHub 议题并让智能体实现工作。你将审查并使用自定义智能体塑造其处理方式，在智能体仪表板中监控和引导会话，并最终审查拉取请求并迭代结果。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加 cloud 智能体遵循的自定义指令 |
| [2. Cloud Agent][ex2] | 异步智能体 | 将议题分配给 Copilot cloud 智能体 |
| [3. 自定义智能体][ex3] | 专业智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本研讨会前，请确保具备：

- [ ] 使用有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 为你的帐户或组织启用 Copilot cloud 智能体

> [!TIP]
> 没有付费计划？经验证的学生可以通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含智能体、MCP、代码审查和 Copilot CLI 功能，因此可以用它完成所有练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud 智能体适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**——除 Copilot Free 外的所有计划。在 Copilot Business 或 Enterprise 中，管理员必须为组织启用该功能。

> [!NOTE]
> 本工作流不涉及 MCP。要了解如何在 Copilot 中使用 MCP 服务器，请参阅 [CLI 工作流](../cli/)或 [VS Code 工作流](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
