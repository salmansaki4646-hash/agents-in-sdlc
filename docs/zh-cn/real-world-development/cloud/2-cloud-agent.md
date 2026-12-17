---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot cloud agent 可以自主处理代码更新和功能添加等任务。完成后，它会创建一个草稿 PR，供开发者审查。这样可以将繁琐任务委派出去，加快开发流程，让开发者专注于更重要的工作。

本课将使用 Copilot cloud agent：

- 自定义代码生成环境。
- 了解如何确保操作安全。
- 了解 issue 范围明确的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商没有留下完善的文档，事实上，代码几乎完全没有文档。团队希望首先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队也准备改善游戏发现体验。他们希望每款游戏的详情页都显示相关游戏，也就是同一类别中的其他游戏，方便访客继续浏览。他们暂时不需要完善的实现，只需要能够用于 UX 验收测试的版本。此任务目前被搁置，优先级低于其他 issue。

这类工作很容易被不断延后，正适合交给 Copilot cloud agent。它可以异步处理任务，让开发者先专注其他工作，之后再回来审查 Copilot 的成果。

## 了解 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像开发者一样在后台处理任务。你可以通过多种方式启动任务，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿 pull request 来跟踪进度、设置工作环境并开始处理任务。任务进行中或完成后，都可以查看 Copilot 会话。解决方案准备好等待审查时，Copilot 会在 pull request 中提及你。

## 明确任务范围的重要性

GitHub Copilot 并非魔法，使用它并不能省去思考。即使看似简单的操作，深入分析后也会发现复杂性，因此请注意合理界定 Copilot cloud agent 任务的范围，详见 [cloud agent 最佳实践][cloud-agent-best-practices]。将它视为 AI 结对程序员：分阶段工作、不断学习和尝试，并根据情况调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

之前的练习介绍了自定义说明及其用途。如果已完成自定义说明练习，就会看到 `.github/copilot-instructions.md` 的作用；如果还没做，现在可以先快速查看。分配任务给 Copilot cloud agent 之前，先只读查看存储库中已有的说明文件，以便稍后观察它们的影响。

在 GitHub Web 界面或正在运行的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：检查 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将说明限定为 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给 cloud agent。查看生成的 pull request 时，留意 TSDoc 注释、TypeScript 约定和文件头注释；这些内容来自上述说明文件。后续练习还会再次检查这些内容。

## 设置 Copilot cloud agent 的开发环境

编写代码通常需要特定环境和设置步骤，以确保一切就绪。将任务分配给 Copilot 时也一样，它会像软件工程师一样处理任务。

Cloud agent 使用 [GitHub Actions][github-actions] 配置工作环境。可以在 `.github/workflows/copilot-setup-steps.yml` 中创建[专用设置工作流][setup-workflow]，在 Copilot 开始工作前安装所需工具和依赖项。本实验已预先设置该工作流，确保 Copilot 可以使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的 "Actions" 选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为你的步骤设置所需的最低权限。Copilot 会获得自己的令牌来执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果未在设置步骤中克隆存储库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件与其他 GitHub 工作流类似，但有几点需要注意：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理 pull request 之前，GitHub Actions 会运行此作业。
- 工作流使用 `workflow_dispatch` 触发器，因此可以在存储库的 **Actions** 选项卡中手动运行工作流，确认其成功，而无需等待 Copilot 启动。

## 添加文档

大家都知道文档很重要，但许多项目中的文档已经过时或根本不存在。这类技术债务经常被忽略，降低工作效率，也让维护代码库或帮助新开发者上手变得更困难。Copilot 擅长生成文档，因此非常适合将这项工作分配给 Copilot cloud agent。它会在后台生成所需文档，后续练习会检查结果。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue**。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的 pull request（PR），标题类似 `[WIP]: Code lacks documentation`。如果列表中还没有新的 PR，请等待一两分钟并刷新页面。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方案。

13. 查看待办事项列表及其计划完成的任务。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到状态更新。

16. 浏览实时会话，了解 Copilot 如何解决问题，包括探索代码和理解现状、暂停思考并制定方案，以及编写代码。

这个过程可能需要几分钟。Copilot cloud agent 的主要目标之一是异步处理任务，让你可以专注于其他工作。接下来利用这一特点，再分配一个任务给 Copilot cloud agent，同时开始编写应用功能。

## 在游戏详情页添加相关游戏部分

GitHub Copilot cloud agent 的一个重要优点是能够分配不同任务，让你专注于一部分工作，而它处理另一部分。为设计团队添加相关游戏部分可能不需要很长时间，但仍然可以将这项工作交给 Copilot cloud agent。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择空白 issue 模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后会看到 issue 第一条评论旁边出现 👀，这表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求。它的工作方式类似软件工程师，因此你不需要一直监控，完成后再进行审查即可。现在可以开始创建和使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。可以将 issue 分配给 cloud agent，让它异步处理任务，例如解决技术债务、创建新功能，或将代码迁移到其他框架。

本课探索了以下内容：

- 自定义代码生成环境。
- 了解如何确保操作安全。
- 了解 issue 范围明确的重要性。
- 将 issue 分配给 Copilot。

Copilot cloud agent 正在后台工作，现在可以开始创建和使用自定义智能体。[Copilot cloud agent 还可以使用 MCP 服务器][cloud-agent-mcp]，并可读取之前模块中介绍的自定义说明。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
