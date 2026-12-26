---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，将议题要求、quality-checks 技能和 Playwright MCP 整合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已经使用 `quality-checks` 技能运行自动化检查，也使用 Playwright MCP 在浏览器中观察筛选功能。现在将这些能力整合到一个具有明确 QA 流程的自定义智能体中。

本课将完成以下任务：

- 了解自定义智能体如何使用指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置文件。
- 选择 QA 智能体，并根据筛选议题检查其发现。

## 场景

Tailspin Toys 希望在创建拉取请求（PR）前，以一致的方式检查需求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义智能体可以协调此 QA 流程，并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置文件中定义的 Copilot 专用版本。配置文件描述智能体的用途、指令和可用工具。本研讨会将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择该角色。

前面介绍的自定义内容各有用途：存储库指令描述团队标准，`quality-checks` 技能封装可重复执行的检查，Playwright MCP 提供浏览器工具，QA 配置文件则指导 Copilot 如何使用这些能力来检查需求并报告发现。它不会取代其他内容，也不需要开启新的对话。

## 创建 QA 配置文件

创建功能 PR 前，让 Copilot 创建可复用的 QA 配置文件。该配置文件将定义 QA 检查内容及其必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 让默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，检查其配置文件，确认 Copilot 记录了预期的 QA 工作流和边界。这样可以避免在只要求验证功能时，智能体遗漏职责或擅自扩大工作范围。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 为必填项；`name` 虽然可选，但填写后会显示清晰的智能体名称。
3. 阅读配置文件指令，确认 QA 从需求开始，遵循存储库指令，运行 `quality-checks` 技能，并使用 Playwright MCP。
4. 确认 QA 会提供支持证据，修改实现代码前会征求同意，也不会提交更改或创建拉取请求。
5. 如果配置文件遗漏上述职责或边界，请让默认智能体修改，然后再继续。

## 根据议题运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置文件后，恢复同一个筛选对话并选择 QA，以便它使用已有上下文中的议题和规划决定。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于刚刚创建智能体，它可能不会显示在可用智能体列表中。不过，仍可通过上述命令启用。

2. 使用以下提示让 QA 智能体检查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. 等待 QA 智能体完成工作。
4. 阅读它生成的报告。

## 总结和后续步骤

你已添加一个可复用的专用角色，并检查了它的工作。本课中，你完成了以下任务：

- 了解自定义智能体如何使用指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置文件。
- 选择 QA 智能体，并根据筛选议题检查其发现。

现在，功能实现、技能更新、QA 配置文件、测试和验证报告都已准备就绪，可以进行检查。接下来，[汇总这些内容并创建功能 PR，使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
