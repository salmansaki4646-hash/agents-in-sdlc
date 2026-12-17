---
title: "练习 2 - 使用 Copilot Agent Mode 添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是应用中最简单的更新，通常也需要修改多个文件并执行测试等操作。开发者的典型流程包括：找到所有相关文件、进行更改、运行测试、调试、发现遗漏的文件并再次修改，循环往复。

Copilot Agent Mode 可以简化这个流程。

Agent Mode 能够在 IDE 中更自主地工作，行为类似开发者：先探索项目结构，进行必要更新，运行测试等任务，并自动修复发现的问题。下面将介绍如何使用 Agent Mode 为网站添加新功能。

> [!NOTE]
> Agent mode 和 cloud agent 名称相似，但适用于不同的工作方式。Agent mode 在 IDE 中执行任务，可以快速反馈并随时交互；cloud agent 则像团队成员一样异步工作，通过 issue 和 pull request 与你协作。

本练习将介绍如何：

- 让 Copilot Agent Mode 探索项目、确定相关文件并协调更改。
- 使用 GitHub Copilot Agent Mode 跨 UI 和数据层实现新功能。
- 在将代码合并到代码库之前，审查 Agent Mode 生成的更改和测试。

## 场景

随着游戏列表不断扩大，希望用户可以按类别和发行商筛选。上一练习已经添加了 publishers helper，现在将使用 Copilot Agent Mode 完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行任何更改前，先探索 Tailspin Toys 网站，了解它目前的功能。

该网站是一个以开发者为主题的桌游众筹平台，可列出游戏并显示详细信息。它是一个单独的 Astro 应用，会在构建时将页面呈现为静态 HTML。页面在 frontmatter 中使用 Drizzle ORM 直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能通过标准 DOM API 和小型、限定范围的 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。按照以下步骤在 GitHub Codespace 中运行网站：

1. 返回 Codespace。上一练习结束后应已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新的终端窗口。
3. 创建并切换到筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出提示，询问是否要为 `http://localhost:4321` 打开浏览器窗口，请选择 **x** 关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost 链接时，会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 网站服务器的专用隧道。

### 浏览网站

网站运行后，可以探索以下主要功能：

- **主页**：显示游戏列表，包括标题、图片和描述。
- **游戏详情页**：选择游戏后会打开详情页，显示标题、描述、发行商和类别等信息。

## 使用 Copilot 探索积压工作

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新对话。不同练习所用的模式和模型不同，步骤中会在需要时说明。

网站的初始实现已经可用，但还可以添加更多功能。先查看积压工作。从模板创建项目时，系统已自动创建一组 issue，可以请 GitHub Copilot 列出这些事项。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。Agent 可以自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并非推荐某一种模型。编写本工作坊时使用了 Claude Sonnet 4.5，因此将其列入说明，希望代码建议相对一致，提供良好的体验。不过，LLM 具有概率性，收到的建议可能与本工作坊描述不同，这是正常且符合预期的。

> [!NOTE]
> 由于 LLM 具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 发送以下提示，请 Copilot 查看 issue 积压工作：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行命令以列出所有 issue。
5. 查看生成的 issue 列表。

注意 Copilot 还根据对用户的帮助程度为 issue 排定了优先级。

## 检查说明文件

让智能体生成代码前，先检查将用于提供上下文的说明文件。本练习将使用 [UI 说明文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 针对不同文件类型的说明文件链接，包括 Astro、Tailwind CSS 和 Drizzle。

> [!TIP]
> 说明文件可以引用其他说明文件和项目文件。路径相对于说明文件所在位置。这种方式便于复用、拆分大型说明集，并提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要对应用进行三项更改：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页面，加入筛选 UI。

此外，合并前需要运行并通过测试。Copilot Agent Mode 可以完成这些任务。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui** 说明文件。

   ![选择 UI 说明文件](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍选择 **Agent**。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5**。
5. 使用以下提示，请 Copilot 根据积压工作中的相关 issue 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并找到相关文件，包括数据层 helper、UI 和测试。然后它会修改文件并运行测试。

   ![Copilot 正在探索项目文件](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个步骤，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂度，这可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会显示 **Keep** 或 **Undo** 按钮，因此无需在工作进行时选择。

7. Copilot 提示时选择 **Continue**，运行测试。

   ![Copilot Chat 提示用户确认运行测试](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，甚至出现测试失败。这没有问题。Copilot 会在生成代码和运行测试之间迭代，直至任务完成且未发现错误。

   ![Copilot Agent Mode 的完整 Chat 会话](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请始终检查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行的网站，探索新功能。
11. 确认功能正常并检查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习中，你使用 GitHub Copilot Agent Mode 为 Tailspin Toys 网站添加了新功能。你了解了如何：

- 使用 GitHub Copilot Agent Mode 跨 UI 和数据层实现新功能。
- 让 Copilot Agent Mode 探索项目、确定相关文件并协调更改。
- 在合并到代码库前审查 Copilot Agent Mode 生成的更改和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建 pull request。

### 额外探索练习 - 实现分页

游戏列表不断变长后，需要实现分页。使用本练习学到的技能，请 Copilot 为网站添加分页。可以考虑：

- 遵循现有最佳实践，包括使用已有说明文件。
- 确定分页方式，例如允许用户选择每页数量，还是使用固定数量。
- 编写提示时，提供 Copilot 所需指导，以便按预期实现功能。
- 可能需要与 GitHub Copilot 多次交互，要求修改并补充上下文。这是正常的协作流程。

## 资源

- [Copilot ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的 agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
