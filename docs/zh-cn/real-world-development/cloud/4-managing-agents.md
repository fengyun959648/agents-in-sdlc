---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几项练习中，你让 Copilot 云智能体处理了三个改进用户体验和添加功能的任务。云智能体虽然能够异步自主工作，但监控任务同样重要。

可以使用多种工具管理分配给云智能体的任务，例如 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看包含未关闭拉取请求（PR）的所有智能体任务，了解智能体执行的操作，也可以引导正在运行的会话。

本课将完成以下任务：

- 查看智能体页面并监控云智能体任务。
- 引导进行中的会话，要求它添加其他功能。

## 场景

将任务分配给智能体以创建高对比度模式后，团队意识到也可以趁此机会添加浅色模式。既然正在更新网站样式并添加切换功能，加入浅色模式也很合理。现在引导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。应能看到已分配给 Copilot 的任务，例如：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，检查 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作进度和实施方案而有所不同。

4. 另请查看右侧显示的拉取请求（PR）面板，可在其中查看 PR 和已更改文件，以便进一步监控。

## 引导云智能体

你已经了解活动任务的状态。现在，在智能体处理高对比度模式时，要求它也添加浅色模式切换。

1. 选择用于添加高对比度模式的会话。具体标题因 Copilot 使用的名称和当前工作状态而异。

   ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成设置并开始工作。出现类似下方的消息时，表示已开始处理。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中的云智能体任务截图，突出显示“在 Copilot 工作时引导活动会话”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务。它会先完成收到消息时正在执行的步骤，然后将新请求加入工作流程。

此过程同样需要几分钟。等待期间，可以暂停并回顾目前学习的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。通过此控制中心，可以跟踪所有活动和已完成的任务、查看正在执行的工作，以及重定向进行中的任务以调整范围或提供更多指导。

本课介绍了以下概念：

- 使用控制中心和智能体页面监控云智能体任务。
- 重定向进行中的会话，要求添加其他功能。

Copilot 正在完成无障碍功能。接下来[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
