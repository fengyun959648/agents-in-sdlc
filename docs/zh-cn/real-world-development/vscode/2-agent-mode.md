---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试等操作。开发人员通常需要查找所有相关文件、进行更改、运行测试、调试、找出遗漏的文件，再次更新……这样的流程会不断重复。

Copilot 智能体模式正是为此而设计的。

Copilot 智能体模式可以在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，再执行所需更新、运行测试等任务，并自动修复发现的问题。现在了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，智能体模式和云智能体适用于两种不同的体验。智能体模式在 IDE 中执行任务，便于快速反馈和交互。云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将介绍：

- Copilot 智能体模式如何探索项目、查找相关文件并协调执行更改。
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- 将 Copilot 智能体模式生成的更改和测试合并到代码库之前，如何进行检查。

## 场景

随着游戏列表不断增加，你希望用户能够按类别和发行商筛选。上一练习中已经添加发行商辅助函数；现在使用 Copilot 智能体模式完成其余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始修改前，先浏览 Tailspin Toys 网站，了解其当前功能。

此网站是一个以开发者为主题的桌游众筹平台，可列出游戏并显示详细信息。它是单个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可重用的数据访问辅助函数位于 `src/lib/`，交互功能则使用标准 DOM API 和范围有限的 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。通过以下步骤，可在 GitHub Codespace 中运行：

1. 返回 Codespace。上一练习结束后应已切换回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，会显示类似以下的 URL 提示：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框询问是否在浏览器中打开 `http://localhost:4321`，选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，以打开网站。

> [!NOTE]
> 在 Codespace 中选择终端的 localhost URL 后，系统会自动将其重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 Codespace 的私有隧道，网站服务器会在该环境中运行。

### 浏览网站

启动网站后，可以浏览其功能。网站的主要部分包括：

- **主页**：显示桌游列表，包括标题、图像和说明。
- **游戏详情页**：选择游戏后会打开详情页，显示标题、说明、发行商和类别等信息。

## 使用 Copilot 查看待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **新聊天**，以开始一个干净的对话。不同练习使用的模式和模型可能不同，具体步骤会在相应位置说明。

网站的初始实现已可正常运行，但还可以添加新功能。先查看待办事项。通过模板设置项目时，系统已自动创建一组议题；现在让 GitHub Copilot 显示这些议题。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。**Agent** 智能体会自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未表示偏好某一种模型。制作本研讨会时使用的是 Claude Sonnet 4.5，因此说明中包含该模型，以便代码建议相对一致并提供更好的体验。不过，LLM 具有概率性，因此你看到的建议可能与研讨会示例不同。这是正常且符合预期的。

> [!NOTE]
> 由于 LLM 的概率特性，Copilot 可能会使用不同的 MCP 命令，但仍应能够完成任务。

3. 使用以下提示，让 Copilot 显示 GitHub 存储库中的待办议题：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行列出所有议题的命令。
5. 查看生成的议题列表。

注意 Copilot 还会根据它认为对用户最有用的程度为议题排序。

## 查看指令文件

让智能体生成代码前，先查看用于向 Copilot 提供工作上下文的指令文件。此处将使用[用户界面（UI）指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看添加功能的总体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向特定文件类型指令的链接，包括 Astro、Tailwind CSS 和 Drizzle。

> [!TIP]
> 指令文件可以链接到其他指令文件和项目文件。路径相对于指令文件所在位置。这样可以复用指令、拆分复杂内容，并提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要对应用进行三项独立更新：

- 在数据层（`src/lib/`）中添加或完善筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页以加入筛选 UI。

此外，合并更改前必须运行并通过测试。Copilot 智能体模式可以代为完成这些任务。

1. 可以继续当前 Copilot 对话，也可以选择 **新聊天**开始新会话。
2. 选择 **添加上下文**、**指令**，然后选择 `ui` 指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍选择了 **Agent**。

   ![显示 Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，让 Copilot 根据待办议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何探索项目并查找相关文件，包括数据层辅助函数、UI 和测试。随后它会开始修改文件并运行测试。

   ![Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会依次探索项目、修改文件并运行测试。根据任务复杂度和代码库大小，这可能需要几分钟。过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，每项更改都会显示 **Keep** 或 **Undo**，因此无需在工作进行时选择。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 面板询问是否允许运行测试的截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能看到测试失败。这是正常的。Copilot 会在代码生成和测试之间反复迭代，直到任务完成且未发现错误。

   ![显示完整 Copilot 智能体模式会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请务必检查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，体验新功能。
11. 确认功能正常并检查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习中，你了解了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加功能，具体包括：

- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 让 Copilot 智能体模式探索项目、查找相关文件并协调实施更改。
- 将 Copilot 智能体模式生成的更改和测试合并到代码库前进行检查。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 加分探索练习 - 实现分页

随着游戏列表不断增长，需要增加分页功能。使用本练习中学到的技能，让 Copilot 更新网站并实现分页。规划代码时可以考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 确定分页的实现方式，例如允许用户选择页大小，或使用固定页大小。
- 编写提示时提供必要指导，以便 Copilot 按照预期完成实现。
- 可能需要多次与 GitHub Copilot 迭代，提出更改并补充上下文。这是使用 Copilot 的正常方式。

## 资源

- [Copilot 的 Ask、Edit 和 Agent 模式：功能和使用时机][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
