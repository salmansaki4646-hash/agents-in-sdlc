---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你与 GitHub Copilot 一起完成了多项改善用户体验和添加功能的任务：为代码添加文档、实现供设计团队迭代的相关游戏功能，以及实现高对比度和浅色模式无障碍功能。现在检查代码更改；如有需要，还可以向 Copilot 提供反馈，改进其结果。

### 场景

如前面多次强调的那样，生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循正常的 DevOps 流程。现在先审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能提出的更改，然后再启用团队其他成员的审查。

## 安全和 GitHub Copilot cloud agent

Copilot cloud agent 会异步且无人监督地执行任务，因此系统设置了安全限制：

- Copilot 对存储库只有读取权限，对工作分支才有写入权限。
- Cloud agent 在 GitHub Actions 中运行，并在独立、临时的环境中工作。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的文档

先查看 GitHub Copilot cloud agent 创建的第一个 pull request（PR），其中包含为代码添加的文档。通过 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。你也可以[自定义或关闭 Copilot cloud agent 防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开 PR 列表。
3. 打开标题类似 **Add missing documentation** 的 pull request。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]**。此时请等待 Copilot 完成工作，可能需要几分钟。

4. PR 准备就绪后，选择 **Files changed** 选项卡并检查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新代码中的 TSDoc 文档注释和其他文档。具体更改可能会有所不同。检查过程中，留意 TSDoc 注释、TypeScript 约定和文件头注释。这些要求来自练习 2 开始时查看的自定义说明文件。
6. 检查完成且确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会出现在 PR 检查部分的队列中。正常情况下，针对这个单体 Astro 应用的项目检查会全部通过。完成检查可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向过程。你可以像在 pull request 或代码行内评论中提及团队成员一样，通过评论提及 Copilot。Copilot 会读取评论，并启动新的会话来处理请求。由于结果具有非确定性，我们无法提供唯一的提示文本。你可以要求 Copilot：

- 在每个代码文件开头添加简短的文件头注释。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 添加一份说明 Astro 应用结构的 README。

1. 添加评论请求 Copilot 修改生成的文档，并像提及用户一样标记 **@copilot**。可以使用上面的建议，也可以提出其他文档相关要求。
2. 选择 **View Session**，观察 Copilot 执行修改。它会启动新会话来处理更改。
3. 选择 **Back to pull request** 返回 PR。

    ![返回 pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成修改后，PR 中会出现新的提交。
5. 选择 **Files changed** 选项卡并检查更改。

可以继续迭代，直到满意为止。之后，将 PR 从草稿状态改为可审查，并合并到 main 分支。

![将 PR 改为可审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在查看 Copilot 为游戏详情页添加相关游戏部分而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，检查生成的代码。
5. 检查完成且确认无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流等待批准的提示。
7. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流会出现在 PR 检查部分的队列中。正常情况下，针对单体 Astro 应用的项目检查会全部通过。检查可能需要几分钟。
9. **可选：** 可以在 Codespace 中切换到该分支，手动测试相关游戏功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称（例如 **copilot/fix-8**），然后运行：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经实现相关游戏功能。和之前一样，可以通过新评论要求 Copilot 更新，例如调整相关游戏的数量，或添加文件头注释和 TSDoc 文档注释。请记住，分配此任务时，你还没有更新自定义说明。Copilot 会在 **Conversation** 选项卡中看到评论，并启动新会话。

## 审查无障碍功能

最后，检查使用无障碍自定义智能体实现的功能。这个 PR 应同时包含练习 3 中要求的高对比度模式，以及练习 4 在 mission control 中追加要求的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]**。请等待 Copilot 完成，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，检查生成的代码。
5. 检查实现，尤其留意：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性，例如 ARIA 标签和键盘导航。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 检查完成且确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会出现在 PR 检查部分的队列中。正常情况下，针对单体 Astro 应用的项目检查会全部通过。检查可能需要几分钟。
10. **可选：** 可以在 Codespace 中切换到该分支，手动测试无障碍功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称，然后运行：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，并确认页面重新加载后设置仍然有效。

注意无障碍自定义智能体如何引导 Copilot 遵循无障碍最佳实践来实现功能。如果发现任何无障碍问题或改进点，可以像处理之前的 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习 - 继续委托任务

将真实积压工作交给 cloud agent，同时专注其他工作，是它最适合的用法。可以在自己的存储库中创建更多 issue 并分配给 Copilot，以培养这种工作方式。以下是一些想法：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 工作流程。通过这些课程，你：

- **检查了存储库附带的自定义说明文件**，以便之后观察它们对 cloud agent 输出的影响。
- **将 issue 分配给 Copilot cloud agent**，并观察它设置环境、制定计划和异步执行任务。
- **创建并使用自定义智能体**处理无障碍工作，添加高对比度和浅色模式切换。
- **使用 Copilot agents 页面作为 mission control**，监控并引导无障碍会话。
- **审查并迭代 cloud agent 的 pull request**，通过提及 `@copilot` 请求修改并批准工作流。

## 回顾和后续步骤

Cloud agent 工作流程已经完成。如果要继续探索，可以尝试其他工作坊：

- 🖥️ **[VS Code 工作坊](../../vscode/)**：直接在 IDE 中探索 Copilot Chat agent mode 和 MCP 集成。
- 💻 **[CLI 工作坊](../../cli/)**：在终端中交付两项经过审查的更改，使用 Plan 和 Autopilot 模式、智能体技能、QA 自定义智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体入口。

也可以在自己的存储库中尝试以下后续任务：

- 将重构或测试覆盖率 issue 分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot agents][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
