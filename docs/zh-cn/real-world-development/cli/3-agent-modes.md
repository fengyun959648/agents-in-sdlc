---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确认实施方案，使用 Autopilot 根据议题构建筛选功能，并在 Interactive 模式下检查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们刚刚为项目添加了一项小功能。更大的改动需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的工作流，帮助我们以正确的方式构建正确的功能。本课将开启一系列课程，带你体验典型的智能体驱动开发流程：从议题生成新功能，确保代码有效、功能符合预期，最终成功合并到项目中。

> [!NOTE]
> 接下来完成这项功能时，请继续使用同一对话和分支。通常，不同类型的文件会分别使用不同分支或 PR；本研讨会为聚焦核心概念而简化了流程。

本课将完成以下任务：

- 从 GitHub 议题开始新的 Copilot 对话。
- 在 Plan 模式下明确需求。
- 使用 Autopilot 模式实现新功能。
- 检查代码。
- 在转发的浏览器中手动验证功能。

继续开发此功能时，你还将更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并创建功能 PR。

## 场景

Tailspin Toys 的游戏目录不断扩充，访客需要按类别和发行商筛选游戏。待办议题描述了这项功能，但组合类别等细节需要在编码前达成一致。你将先使用 Plan 模式确定这些决定，然后授权 Autopilot 在明确范围内实现功能。

## 背景

在开发流程中引入 AI 编码智能体并不会改变基本原则，反而让这些原则更为重要。大多数开发者遵循的流程大致如下：

1. 从已提交的议题开始，其中描述了需要完成的工作。
2. 制定实现方案。
3. 编写并检查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码通过审查且持续集成成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数流程都与上述内容类似。

遵循这一标准流程，可以确保 AI 生成的代码满足需求，并经过与手写代码相同的审核流程。

## 对话模式

**对话模式**决定智能体可以自主完成多少工作。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式之间切换：

- **Interactive**：你与智能体协作。智能体提出更改建议，并等待你的输入后再继续。
- **Plan**：智能体先制定计划，且不能编辑项目文件。
- **Autopilot**：智能体自主工作，编写代码、运行测试并反复改进，直到认为任务已完成。

先使用 Plan 模式并检查计划，然后再使用 Autopilot 实现计划。

## 从议题开始

开始筛选功能前，返回 Codespace 并确保存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **议题** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用箭头键选中标题为 **允许用户按类别和发行商筛选游戏** 的议题。
9. 按 <kbd>C</kbd> 将议题添加到提示中，并返回 **会话** 选项卡。

请注意，提示现在以 `#7`（或类似编号）开头。`#` 可用于将 GitHub 上的议题或拉取请求（PR）添加到上下文中。

## 规划筛选功能

规划能让你在交由 Copilot 执行任务前，先明确实现功能或完成工作的方案。对于复杂任务，花些时间规划总是有益的。现在切换到 Plan 模式，让 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后，输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会开始制定计划：先探索项目，再确定最佳方案。

3. 在此过程中，Copilot 可能会询问筛选功能应如何工作。根据你的偏好回答，没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并检查计划。
6. 如果计划的任何部分与你的决定不符，请让 Copilot 修改。

## 批准 Autopilot

计划已经制定并检查完毕，现在开始实现。使用 Autopilot 让 Copilot 执行计划。

Autopilot 会让 Copilot 反复处理问题，直到它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或你所用版本中名称相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按照既定计划反复执行、生成代码并运行测试。

> [!NOTE]
> 批准后可能会立即开始实现，因此请先检查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 检查并验证实现

生成的代码与其他代码一样，合并前需要检查。现在检查代码并运行网站，确认功能正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能的实现和测试。
3. 根据议题和规划时的决定检查实现结果。
4. 检查完代码后，按 <kbd>Esc</kbd> 退出差异视图。
5. 检查项目的验证结果，并让 Copilot 解决任何失败项。

## 体验新功能

代码看起来不错，但实际运行效果如何？像之前一样启动应用，并通过 Codespaces 转发端口打开网站。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 提示端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 尝试按类别、发行商筛选，以及规划时确定的组合方式。
4. 确认重置和无结果时的行为符合议题要求和你的决定。
5. 返回 Codespace，并让 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你已使用不同的对话模式构建并检查功能。本课中，你完成了以下任务：

- 从 GitHub 议题开始新的 Copilot 对话。
- 在 Plan 模式下明确需求。
- 使用 Autopilot 模式实现新功能。
- 检查代码。
- 在转发的浏览器中手动验证功能。

接下来，通过[添加自定义指令][next-lesson]深入了解代码生成，确保代码遵循文档化的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
