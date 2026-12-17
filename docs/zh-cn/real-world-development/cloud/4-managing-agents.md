---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot cloud agent 处理了三个改善用户体验和添加功能的任务。Cloud agent 虽然是异步、自主运行的，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的 [agents 页面][agents-page]。在这个 mission control 中，可以查看所有包含开放 pull request（PR）的智能体任务，检查已执行的操作，还可以引导正在运行的会话。

本课将：

- 探索 agents 页面，监控 cloud agent 任务。
- 引导正在运行的会话，要求添加额外功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以顺便添加浅色模式。由于已经在更新网站样式并添加切换功能，因此增加浅色模式很合适。你将引导智能体，同时实现高对比度和浅色模式。

## 查看 Copilot cloud agent 任务

先查看分配给 Copilot cloud agent 的所有任务的当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。列表中应包含你分配给 Copilot 的任务，例如：
   - 为代码库添加文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 具体步骤会因 Copilot 工作进度和采用的方法而异。

4. 同时查看右侧的 pull request（PR）窗格，以监控 PR 和已更改文件。

## 引导 cloud agent

现在已经了解当前任务状态，可以要求 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择添加高对比度模式的会话。确切标题会因 Copilot 采用的名称和当前工作状态而异。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始执行任务。出现类似下方的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents 页面中的 cloud agent 任务，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务。完成发送提示时正在执行的步骤后，它会将新要求纳入工作流程。

整个过程需要几分钟，可以借此机会回顾目前学到的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，这是监控并引导 GitHub Copilot cloud agent 任务的中心位置。可以跟踪所有正在进行和已完成的任务、检查处理过程，以及重定向正在运行的任务来调整范围或提供额外指导。

本课探索了以下内容：

- 使用 mission control 和 agents 页面监控 cloud agent 任务。
- 重定向正在运行的会话，请求添加额外功能。

Copilot 正在完成无障碍功能。接下来，将[迭代 Copilot 创建的 pull request][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
