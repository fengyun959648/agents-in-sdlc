---
title: "练习 6 - 迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← 上一课：监控和管理智能体][previous-lesson] |
| :-- |

## 检查工作

在本实验中，你已使用 GitHub Copilot 完成多项改善用户体验和添加功能的任务：通过智能体模式在客户端和服务器端实现筛选功能，使用 Playwright MCP 服务器在浏览器中手动测试，然后使用自定义智能体实现高对比度和浅色模式切换，并在会话进行期间引导智能体扩展工作。现在发布这些本地更改，并像团队一样审查它们。

### 场景

引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。Copilot 生成的内容仍需要经过正式审查。现在将无障碍更改从 Codespace 推送到分支、创建拉取请求，并在邀请团队其他成员前检查差异。

## 发布无障碍功能

你在[练习 4][exercise-4]和[练习 5][exercise-5]中使用无障碍自定义智能体实现了高对比度和浅色模式切换。这些已提交的更改保存在 Codespace 中。现在将它们推送到分支并创建拉取请求，供团队审查。

1. 返回 Codespace。
2. 在 VS Code 中打开 **源代码管理**视图。
3. 确认无障碍更改已提交。如果练习 5 中仍有未提交更改，请先暂存并提交，使用清晰的提交消息，例如 `Add high-contrast and light-mode toggles`。
4. 选择 **Publish Branch**（或使用 **...** 菜单 → **Push**）发布分支。
5. VS Code 会提示你在 github.com 上打开新分支。接受提示，或手动打开存储库并在分支横幅中选择 **Compare & pull request**。
6. 设置清晰的标题（例如 `Add high-contrast and light-mode toggles`），并简要说明完成了哪些更改及其原因。
7. 选择 **Create pull request**。
8. 创建 PR 后，选择 **Files changed** 选项卡，端到端地检查工作。重点查看：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性，例如 ARIA 标签和键盘导航。
   - 管理模式切换的 JavaScript/TypeScript 代码。

9. 返回 **Conversation** 选项卡。
10. 如果工作流等待批准，请选择 **Approve and run workflows**。

    ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

11. 等待工作流运行完毕。如果一切正常，检查应会通过。

> [!TIP]
> 想获取对无障碍工作的第二种意见？在 PR 评论中提及 `@copilot`，并提出“检查此 PR 是否还有其他 WCAG 问题”或“建议改进键盘导航”等请求。Copilot 会启动新会话来处理评论。

## 可选练习 - 继续在本地探索

在 IDE 中与智能体迭代协作是一项需要反复练习的技能。可以在 VS Code 中启动后续会话，尝试以下任务：

- 在游戏详情页添加支持者兴趣表单。
- 为游戏列表页实现分页。
- 为 `src/lib/` 中的数据访问辅助函数添加输入验证和错误处理。
- 扩展无障碍智能体的工作范围，例如审查整个网站的键盘焦点顺序。

## 总结

恭喜，你已完成 VS Code 路径。本实验中，你：

- **使用 Playwright MCP 手动测试功能。**添加 Playwright MCP 服务器，让 Copilot 操作浏览器，在创建 PR 前验证筛选功能。
- **使用智能体模式协调跨栈更改。**在单个会话中添加筛选功能，涉及客户端、服务器端和测试。
- **使用自定义智能体。**从智能体选择器中选择无障碍专用智能体，并观察它如何根据存储库实现高对比度模式。
- **管理并引导智能体会话。**以内联方式检查提议的更改、接受所需更改，并通过后续提示在同一会话中添加浅色模式。
- **通过拉取请求完成工作流。**发布本地工作，并像团队一样端到端地检查。

## 回顾和后续步骤

必需的 VS Code 路径到此结束，可以结束本研讨会。

如果要进一步了解 Copilot 智能体功能，其他路径会通过不同界面介绍相关场景：

- 💻 **[CLI 路径](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、技能、自定义 QA 智能体、Playwright MCP、Agent Merge 和上下文感知交接。
- ☁️ **[云智能体路径](../../cloud/)** — 将议题分配给云智能体，通过智能体页面监控会话，并异步迭代拉取请求。

也可以继续扩展当前项目。[awesome-copilot][awesome-copilot] 提供了可调整使用的指令文件、自定义智能体和技能。

若要进行可选扩展，[可选：集成 Foundry][exercise-7]将使用 VS Code 和 Microsoft Foundry Toolkit 准备模型、部署 Backer Concierge，并将其连接到网站。

## 资源

- [GitHub Copilot][github-copilot]
- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
