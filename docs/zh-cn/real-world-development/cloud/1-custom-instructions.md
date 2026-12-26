---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按照特定方式完成，或者 Copilot 应了解某些背景信息，就应确保它能够获取这些上下文。[指令文件][instruction-files]可以提供这些指导，让 Copilot 不仅了解要做什么，也了解应该如何完成。

本练习将完成以下任务：

- 了解项目上下文、编码指南和文档标准如何通过存储库自定义指令及按路径限定的指令文件传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的全局存储库标准。

> [!NOTE]
> 与 VS Code 和 CLI 路径不同，本练习不会比较修改前后的提示。Copilot 云智能体会异步处理 GitHub 议题，因此很难实时并排展示指令的影响。之后查看云智能体创建的拉取请求时，可以了解指令文件对结果的影响。

## 指令文件

### 场景

和优秀的开发团队一样，Tailspin Toys 也制定了开发实践指南和要求，包括：

- 数据层必须始终包含单元测试。
- UI 应使用深色模式，并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加一段注释，说明文件用途。

通过指令文件，可以确保 Copilot 获得正确的信息，并按照上述实践完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和要求。你可以指定编码约定、使用的库，以及希望添加的注释类型。可以为整个存储库创建指令，也可以针对特定任务或文件类型创建指令。

指令文件有两种类型：

- `.github/copilot-instructions.md`：每次请求都会发送给 Copilot 的单个指令文件。它应包含适用于存储库大多数请求的项目信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建的指令文件。可用于指定 TypeScript 或 Astro 等语言的指南，也可用于创建 UI 组件或新单元测试等任务。

> [!NOTE]
> 在 IDE 中，自定义指令仅用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体生成代码时，会使用存储库级指令文件以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot [还支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

完整介绍如何创建指令文件超出了本研讨会的范围。不过，示例项目展示了有代表性的做法：

- 让 `copilot-instructions.md` 专注于项目级指导，例如项目简介、结构和全局编码标准。
- 使用 `*.instructions.md` 文件提供针对文件类型（例如单元测试、Astro 组件和数据层）或特定任务的指令。
- 使用自然语言并保持清晰。提供代码应有和不应有的示例。

创建指令文件没有唯一正确的方法，正如使用 AI 也没有唯一的方法。通过实践可以逐步发现最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的指令文件集合。浏览此项目时，你会看到针对多种任务的指令文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。不同界面提供不同方式，例如 VS Code 中的 **配置 Chat → 生成智能体指令**，或 Copilot CLI 中的 `/init`。相关课程会介绍相应界面的具体操作。
>
> 如果需要模板或起点，可以查看 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义指令文件

花些时间阅读存储库附带的指令文件，包括一个核心 `copilot-instructions.md` 文件和针对不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，了解项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。它们适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件。这里包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它指定了相对于存储库根目录的 glob，用于确定指令适用的文件。例如，任何匹配 `**/*.test.ts` 的 TypeScript 测试文件都符合条件。
5. 查看此项目中针对单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。查看它指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型指令集拆分成小型可复用文件，并提供供 Copilot 参考的示例。（这些路径相对于指令文件，而非存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求添加代码文档。接下来的步骤将添加 TSDoc 文档注释和文件注释头的规则。

## 添加新的存储库标准

接下来是本练习唯一需要编辑的内容：添加项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释头。之后在本路径中将议题分配给 Copilot 时，云智能体会使用这些规则。

开始编辑前，先创建一个分支（云智能体会从议题目标分支读取指令，但仍建议单独提交这些更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将存储库编码标准记录下来，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分应位于第 27 行附近。注意它记录了项目编码标准，但尚未涉及代码文档，因此生成的辅助函数没有文档注释。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在存储库级文件 `.github/copilot-instructions.md` 中设置全局指导，也可以使用 `*.instructions.md` 文件指定语言、文件类型或任务的指南。项目级文件适合存放刚刚添加的文档注释规则等全局标准。

## 提交、推送并合并指令更新

云智能体会读取议题目标分支中的指令。下一课将把议题分配给 Copilot，它会从 `main` 创建分支，因此必须先将指令更改合并到 `main`，云智能体才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一课中，云智能体将使用这些指令处理分配的议题。

> [!TIP]
> 如果希望在本研讨会中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。此处创建分支是为了模拟真实项目中的处理方式。

## 总结和后续步骤

你已了解 Copilot 如何获取项目中的指令文件上下文，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。接下来几个练习中，可以在云智能体生成的拉取请求中看到此标准的应用。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
