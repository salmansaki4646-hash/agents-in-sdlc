---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、说明更新、技能更新、质量保证 (QA) 配置和测试都保存在同一分支上。现在一起审查这些更改并创建 pull request。你已自行合并星级评分 pull request（PR）；这次将让 **Agent Merge** 管理该流程。

> [!NOTE]
> 通常会将功能、说明更新、技能更新和 QA 智能体拆分到几个独立 PR。为简化工作坊流程，这里将整个筛选和质量工作流保留在同一会话和分支中，并将所有工作纳入此 PR。

本课将：

- 了解 Agent Merge 及其如何自动执行合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 审查后再授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你使用 Copilot 规划、实现并验证了功能。现在，Tailspin Toys 希望自动执行剩余的 PR 工作，同时仍由开发者控制合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动处理在 GitHub Copilot app 中完成 pull request 所需的后续工作。启用后，应用会话会读取 PR 并处理阻塞项，包括修复失败的持续集成 (CI) 检查、回应审查意见，以及在需要时执行 rebase；GitHub 允许后，它会立即合并。该功能在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

此前你一直自行选择 **Merge pull request**。Agent Merge 可以代为处理，但它编辑代码和合并的能力仍需要你明确授权。授予合并权限前，先审查它允许执行的操作及工作内容。

## 使用 Agent Merge 管理 PR

所有代码都已创建并审查，现在让 Agent Merge 管理 PR 流程。

1. 使用智能体选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会显示为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。仅选择下拉菜单选项并不会启动流程。

Agent Merge 流程随即启动，它会：

- 创建包含标题和说明的 pull request。
- 如果会话从 issue 开始，则在说明正文中引用相关 issue。
- 对目标分支执行 rebase，或处理潜在合并冲突。
- 监视 CI 流程，确保所有检查通过。
- 监视 PR 中其他开发人员或 Copilot 代码审查提供的反馈，并进行更新以解决这些意见。
- 可以选择在所有操作成功后自动合并 PR。

接下来让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，先审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁有勾选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟踪进度并解决报告的阻塞项。继续前确认 PR 状态为 **Merged**；启用了合并权限或智能体仍在运行，都不代表 PR 已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或缺失的权限。继续前先解决这些阻塞项。

## 总结和后续步骤

你自动执行了开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理 pull request。本课中，你：

- 了解了 Agent Merge 及其如何自动执行合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，将[使用现有画布并创建分类画布][next-lesson]，探索与智能体协作检查、规划和可视化工作的更丰富方式。

## 资源

- [使用 GitHub Copilot app 管理 issue 和 pull request][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
