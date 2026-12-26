---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 检查工作

在本实验中，你已与 GitHub Copilot 一起完成多项改善用户体验和添加功能的任务，包括为代码添加文档、为设计团队构建可迭代的相关游戏功能，以及实现高对比度和浅色模式切换等无障碍功能。现在检查代码更改，并在必要时向 Copilot 提供反馈，改进其工作。

### 场景

如前所述，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。始终应检查生成的代码，并遵循正常的 DevOps 流程。现在，在允许团队其他成员参与审查前，先检查 GitHub Copilot 生成的代码文档、相关游戏功能和无障碍功能。

## GitHub Copilot 云智能体的安全性

Copilot 云智能体会在没有监督的情况下异步执行任务，因此设置了一些安全限制：

- Copilot 对存储库只有读取权限，对其工作分支只有写入权限。
- 云智能体在 GitHub Actions 中运行，并创建独立的临时环境。
- 任何 GitHub Actions 工作流都必须经过人工批准后才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 检查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个拉取请求（PR），其中为代码添加了文档。使用 GitHub.com 的标准 PR 界面检查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限地访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会显示 **[WIP]** 标记。此时请等待 Copilot 完成任务，这可能需要几分钟。你可以休息一会儿，或回顾目前学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并检查更改。

   ![已更改文件选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，包括新添加的 TSDoc 文档注释和其他文档。具体更改可能有所不同。

   检查时，查看 TSDoc 文档注释、TypeScript 约定和文件注释头。这些要求来自练习 2 开始时查看的自定义指令文件。

6. 检查完更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应会显示在 PR 的检查区域中。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 更改

与 Copilot 协作处理拉取请求并非单向沟通。你可以像提及团队成员一样，在 PR 评论或代码内联评论中提及 Copilot。Copilot 会读取评论，并启动另一个会话来处理请求。由于生成结果并非确定的，无法给出固定提示文本。可以要求 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用的结构。

1. 添加评论，请求改进生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上述建议之一，也可以提出其他与代码库文档相关的要求。
2. 选择 **View Session**，查看 Copilot 如何处理任务。注意 Copilot 会启动新会话进行更新。
3. 可以选择 **Back to pull request** 返回拉取请求。

   ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中应会显示新的提交。
5. 选择 **Files changed** 选项卡并检查更改。

可以继续迭代，直到满意为止。满意后，可以将 PR 从草稿状态改为准备审查，然后合并到 main 分支。

![将 PR 标记为准备审查](../../../_images/ex7-ready-for-review.png)

## 检查相关游戏功能

接下来查看 Copilot 为解决“在游戏详情页显示相关游戏”议题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，检查生成的代码。
5. 检查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流等待批准的提示。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流应会显示在 PR 的检查区域中。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。
9. **可选：**可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已实现相关游戏功能。和之前一样，可以通过迭代向 Copilot 请求更新，例如调整显示的相关游戏数量，或要求添加文件注释头和 TSDoc 文档注释（请记住，此议题是在更新自定义指令**之前**分配的）。可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 检查无障碍功能

最后检查通过无障碍自定义智能体实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 中在控制中心要求添加的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会显示 **[WIP]** 标记。此时请等待 Copilot 完成，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，检查生成的代码。
5. 检查实现，尤其关注以下内容：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性，例如 ARIA 标签和键盘导航。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 检查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应会显示在 PR 的检查区域中。如果一切正常，单体 Astro 应用的项目检查将通过。此过程可能需要几分钟。
10. **可选：**可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认它们正常工作且页面重新加载后设置仍然有效。

注意自定义无障碍智能体如何引导 Copilot 按照无障碍最佳实践实现功能。如果发现无障碍问题或改进机会，可以像处理之前的 PR 一样，在评论中提及 **@copilot** 并要求更新。

## 可选练习 — 继续委派任务

云智能体适合处理真实待办事项，让你可以转而处理其他工作。可以在存储库中创建更多议题并分配给 Copilot，培养这种工作习惯。以下是一些建议：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体路径。本系列课程中，你：

- **检查了此存储库附带的自定义指令文件**，以便稍后观察这些指令对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，并观察它如何设置环境、规划和异步执行任务。
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为控制中心**，在无障碍会话进行期间监控并引导它。
- **检查并迭代云智能体的拉取请求**，通过提及 `@copilot` 请求更改并批准工作流。

## 回顾和后续步骤

云智能体路径已经完成。如需继续探索，其他路径会通过不同界面介绍相关场景：

- 🖥️ **[VS Code 路径](../../vscode/)** — 在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 路径](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接功能。

在自己的存储库中，还可以尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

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
