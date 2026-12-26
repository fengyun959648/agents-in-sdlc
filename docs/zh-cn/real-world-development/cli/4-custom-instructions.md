---
title: "第 4 课 - 使用自定义指令指导 Copilot"
description: "了解存储库指令，添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要按照特定方式完成，应向 Copilot 提供相应指导。[指令文件][instruction-files]不仅描述你需要什么代码，还会说明代码应如何组织。现在已经实现筛选功能，接下来将了解 Copilot 使用的指令、添加文档标准，并将其应用到代码中。

本课将完成以下任务：

- 了解存储库指令和按路径限定的指令文件如何提供给智能体。
- 更新指令文件，确保遵循编码标准。
- 了解指令文件对代码的影响。

## 场景

和其他优秀的开发团队一样，Tailspin Toys 也制定了开发实践指南和要求，包括：

- 注释应解释目的和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如有可注入的 `db` 参数，也应记录。
- 可重用 Astro 组件应说明其 `Props` 约定；相关代码更改时，注释也应保持更新。
- 应保留现有格式和 lint 指南。

通过指令文件，可以确保 Copilot 获得正确的信息，并遵循以上实践完成任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和要求。你可以指定编码约定、库，以及希望添加的注释类型。可以为整个存储库创建指令，也可以针对特定文件类型创建指令。

指令文件有两种类型：

- `.github/copilot-instructions.md`：每次请求都会发送给 Copilot 的单个指令文件，适用于存储库的大多数请求。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指南的文件。

> [!NOTE]
> 其他指令格式及其支持情况因环境而异。依赖某种格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 查看项目中的自定义指令文件

起始项目中已经包含一组指令文件。先查看现有内容，再进行更改，以了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（而非终端）打开 `.github/copilot-instructions.md`。
3. 浏览文件，了解项目简介和编码指南。此文件适用于 Copilot 在此存储库中的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。这里包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它指定了决定指令适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它对其他指令文件和现有项目文件的链接。这样可以将较大的指令集拆分成小型可复用文件，并链接到可参考的示例。

## 更新指令文件以符合团队指南

现有文件已经提供了良好基础，但仍有遗漏。现在修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，大约位于第 35 行。
2. 在最后一个项目符号后添加以下内容：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 应用更新后的指南

Copilot CLI 会在对话开始时加载存储库指令。保存指令后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时加载新指南。

1. 如果筛选对话仍在进行，请输入 `/exit` 关闭对话。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指南：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，检查已更改的 TypeScript 文件。查看新生成的 TSDoc 注释，并确认其准确说明代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何加载指令，并将新标准应用于功能。本课中，你完成了以下任务：

- 了解存储库指令和按路径限定的指令文件如何提供给智能体。
- 更新指令文件，确保遵循编码标准。
- 了解指令文件对代码的影响。

接下来，[自定义并运行 `quality-checks` 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建有效自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
