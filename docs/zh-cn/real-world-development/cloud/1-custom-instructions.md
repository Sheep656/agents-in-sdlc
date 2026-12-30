---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解一些背景信息，就应确保它能获取这些上下文。[说明文件][instruction-files]可以提供此类指导，让 Copilot 不仅了解你希望它做*什么*，还了解*如何*完成任务。

本练习将介绍如何：

- 通过存储库自定义说明和按路径应用的说明文件，向 Copilot 提供项目专属上下文、编码指南和文档规范。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级规范。

> [!NOTE]
> 与 VS Code 和 CLI 工作环境不同，这里不运行前后对比提示词。Copilot 云智能体会异步处理 GitHub 议题，因此很难实时并排展示其影响。稍后审查云智能体生成的拉取请求时，你会看到说明文件的影响。

## 说明文件

### 场景

Tailspin Toys 制定了一些开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加说明该文件用途的注释块。

通过说明文件，可以确保 Copilot 获得正确信息，按上述实践完成任务。

### 自定义说明

自定义说明可以向 Copilot 提供上下文和偏好，帮助它理解编码风格和要求。你可以指定编码规范、库，甚至希望加入的注释类型。说明既可以适用于整个存储库，也可以限定于特定文件类型或任务。

说明文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送给 Copilot 的单个说明文件。它应包含项目级信息，例如大多数聊天或 CLI 请求都适用的技术栈、项目概述、最佳实践和总体指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建的文件，例如为 TypeScript 或 Astro 提供语言指南，或指导如何创建 UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，说明文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级说明文件和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot 还[支持其他规范的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

完整讨论如何创建说明文件超出了本实验的范围，但示例项目展示了常见方法。总体来说：

- 将 `copilot-instructions.md` 中的说明集中于项目级指导，例如项目内容、项目结构和全局编码规范。
- 使用 `*.instructions.md` 文件提供针对特定文件类型（例如单元测试、Astro 组件、数据层）或任务的说明。
- 使用自然语言，并清楚地说明要求。提供代码应当如何编写（以及不应如何编写）的示例。

编写和使用 AI 没有唯一正确的方式。通过试验，你会逐渐了解什么最适合自己的项目。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应当有一组完善的说明文件。浏览当前项目中的说明文件时，可以看到它们涵盖了多种任务，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮你生成说明文件。不同产品界面提供的功能有所不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。与当前界面相关的课程会在适当位置介绍这些功能。
>
> 需要模板或起点？可以探索 [awesome-copilot][awesome-copilot]，其中包含大量说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览项目中的自定义说明文件

花点时间阅读此存储库自带的说明文件，其中包括一个核心 `copilot-instructions.md` 文件，以及一组面向不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub Web 界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。留意 **Code standards** 下的 **GitHub Actions Workflows** 子部分。这些内容适用于任何 Copilot 交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件。这里有针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置一个相对于存储库根目录的 glob，用来确定哪些文件适用这些说明。例如，它会匹配任何 TypeScript 测试文件（例如 `**/*.test.ts`）。
5. 查看此项目的单元测试创建指南。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件底部。留意其中指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的说明集拆分成较小、可复用的文件，并为 Copilot 提供可遵循的示例。（这些路径相对于说明文件所在位置，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码规范，但尚未要求提供代码文档。接下来会添加 TSDoc 文档注释和文件头注释规范。

## 添加新的存储库规范

下一步只需进行一项编辑：添加一条项目级规则，要求代码文档采用 TSDoc 文档注释和文件级注释头。稍后分配的议题会让云智能体读取该规范。

开始编辑前，先创建分支（云智能体会读取议题目标分支中的说明，但仍然应规范提交更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加一条编码规范，改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分应位于第 27 行附近。它记录了项目编码规范，但还没有包含代码文档要求，这就是之前生成的辅助函数没有文档注释的原因。
3. 在现有规范下方添加以下 Markdown 内容，要求 Copilot 为文件添加注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以将项目级指导添加到存储库根目录的 `.github/copilot-instructions.md`，也可以使用 `*.instructions.md` 文件为特定语言、文件类型或任务提供说明。项目级文件适合放置诸如文档注释规范等全局编码标准。

## 提交、推送并合并说明更新

云智能体会读取议题目标分支中的说明。下一练习中，将议题分配给 Copilot 时，它会从 `main` 分支创建新分支。因此，说明更改必须先合并到 `main`，云智能体才能使用。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求，并合并该 PR。后续练习中，云智能体处理议题时就会读取这些说明。

> [!TIP]
> 如果希望直接在 `main` 上操作，也可以跳过分支步骤并直接提交到 `main`。此处采用分支，是为了模拟真实项目中的工作方式。

## 总结与后续步骤

你探索了 Copilot 如何读取项目说明文件，并添加了新的存储库级规范。在接下来的工作环境中，你将：

- 探索项目专属上下文、编码指南和文档规范如何通过存储库自定义说明和按路径应用的说明文件提供给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级规范。

接下来，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更优 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
