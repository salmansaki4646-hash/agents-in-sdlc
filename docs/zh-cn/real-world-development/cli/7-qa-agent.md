---
title: "练习 7 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，将 issue 要求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中检查筛选体验。现在将这些能力整合到自定义智能体中，为 QA 定义清晰的流程。

本课将：

- 了解自定义智能体如何结合说明、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选 issue 查看其结果。

## 场景

Tailspin Toys 希望在打开 pull request（PR）前，以一致的方式检查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义智能体可以协调这套 QA 流程，并生成可复用报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件说明智能体的用途、指令和可用工具。本工作坊将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用的不同自定义功能各有用途：存储库说明描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置则指导 Copilot 如何利用这些能力评估需求并报告发现。它们彼此互补，不会取代对方，也不需要启动另一场对话。

## 创建 QA 配置

在打开功能 PR 之前，请 Copilot 创建一个可复用的 QA 配置。该配置将定义 QA 执行的检查及其必须遵循的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，先检查其配置，确认 Copilot 理解了 QA 工作流程和边界。这样可避免只想验证功能时，智能体却进行不完整或范围过大的更改。

1. 输入 `/diff`，打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 为必填项；`name` 可选，但填写后会显示明确名称。
3. 阅读配置说明，确认 QA 会从需求开始，遵循存储库说明，运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据、修改实现代码前会先询问，而且不会提交更改或创建 pull request。
5. 如果生成的配置遗漏上述职责或边界，请默认智能体修改后再继续。

## 根据 issue 运行 QA

Copilot CLI 会在对话启动时加载项目智能体。创建配置文件后，恢复同一筛选对话并选择 QA，使其能够使用已有的 issue 和规划决定。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建的智能体可能不会立即出现在可用智能体列表中，但仍可以使用上述命令启用。

2. 使用以下提示，请 QA 智能体检查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体会开始工作。
4. 完成后阅读它提供的报告。

## 总结和后续步骤

你添加了一个可复用的专用角色，并检查了它的工作。本课中，你：

- 了解了自定义智能体如何结合说明、技能和 MCP 工具。
- 创建并检查了 QA 配置。
- 选择 QA 智能体，并根据筛选 issue 查看其发现。

现在，功能实现、技能更新、QA 配置、测试和验证报告都已准备好等待检查。接下来，将[汇总更改、创建功能 PR 并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
