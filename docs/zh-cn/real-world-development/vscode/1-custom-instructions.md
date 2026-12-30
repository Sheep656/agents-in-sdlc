---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解一些背景信息，就应确保它能获取这些上下文。可以通过多种方式向 Copilot 提供特定上下文，其中最重要的是[说明文件][instruction-files]，它们能为代码生成提供指导。

本练习将介绍如何：

- 通过存储库自定义说明和按路径应用的说明文件，向 Copilot 提供项目专属上下文、编码指南和文档规范。
- 在当前说明文件的指导下，生成用于筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级规范。
- 再次运行相同提示词，观察生成的代码如何遵循新规范。
- 将说明更新和筛选功能切片提交到 `main`，让 Copilot 在下一练习中使用更新后的指南。

> [!CAUTION]
> 生成的代码可能不符合所有规范。Copilot 的行为具有非确定性。本练习的重点是观察更新说明后行为的*整体趋势*，而不是让生成结果逐字匹配示例。

## 说明文件

### 场景

Tailspin Toys 制定了一些开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加说明该文件用途的注释块。

通过说明文件，可以确保 Copilot 获得正确信息，按上述实践完成任务。

### 自定义说明

自定义说明可以向 Copilot 提供上下文和偏好，帮助它理解编码风格和要求。你可以指定编码规范、库，甚至希望加入的注释类型。说明既可以适用于整个存储库，也可以限定于特定文件类型。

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

## 为更改创建分支

遵循最佳实践，为更改创建一个分支。

1. 返回上一练习中使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux），打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新说明前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新对话。模式和模型选择因练习而异；每个步骤会在相关处说明。

要查看自定义说明的影响，先在当前说明文件生效时发送提示词。稍后更新说明后，再次发送相同提示词，比较结果。

1. 关闭之前练习留下的编辑器标签页，让 Copilot 只获取你希望提供的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应存放的位置。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，让 Copilot 能够应用文件更改。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改辅助函数文件和测试。
6. 留意建议的辅助函数是一个类型化函数：它接受 `db` 客户端作为第一个参数，并返回类型化的发行商数组。这来自 `.github/instructions/drizzle.instructions.md` 中适用于 `src/lib/*.ts` 的数据层约定。
7. 留意建议的代码**缺少** TSDoc 文档注释和文件头注释。

> [!CAUTION]
> Copilot 具有概率性，因此它也有可能在没有相关说明的情况下添加文档注释。即使如此也没有问题；本练习的重点仍是观察添加说明后行为的一致性变化。

## 添加新的存储库规范

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加一条编码规范，改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分应位于第 27 行附近。它记录了项目编码规范，但还没有包含代码文档要求，这就是刚才生成的辅助函数没有文档注释的原因。
3. 在现有规范下方添加以下 Markdown 内容，要求 Copilot 为文件添加注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以将项目级指导添加到存储库根目录的 `.github/copilot-instructions.md`，也可以使用 `*.instructions.md` 文件为特定语言、文件类型或任务提供说明。项目级文件适合放置诸如文档注释规范等全局编码标准。

## 再次运行提示词并查看变化

1. 返回 Copilot Chat，选择 **New Chat** 清除上下文。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 关注正确的文件。
3. 发送与之前**相同的提示词**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意建议的文件现在会以类似以下的注释块开头：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的发行商数据访问辅助函数。
    * 提供从数据库检索发行商信息的函数。
    */
   ```

5. 留意建议的函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * 返回所有发行商及其 ID 和名称的列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 会解析为发行商对象数组的 Promise。
    */
   ```

现在，你已引导 Copilot 遵循新的项目规范，并将其应用到真实代码中，后续练习会继续基于这些代码开展工作。

## 提交说明并推送分支

说明文件和存储库中的其他内容一样，都应通过源代码管理进行维护。现在将更新推送到存储库。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux），打开新终端。
2. 在终端中运行以下命令，确认说明更新和辅助函数更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交说明更新，以及 Copilot 为辅助函数基础所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他相关更新（例如测试），也要添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送完成后，创建拉取请求，并关联到待办事项中的文档规范议题。虽然可以手动操作，但也可以提示 Copilot 查找议题、创建用于关闭该议题的 PR，然后合并 PR。

> [!NOTE]
> 本练习会首次让 Copilot 代表你在 GitHub 上执行操作。项目模板已配置 GitHub 工具，因此无需另行设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。请按照提示完成操作。后续练习会介绍此连接的工作方式（Model Context Protocol）。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认在智能体选择器中选中 **Agent**。
3. 让 Copilot 查找更新说明文件的议题，并从当前分支创建 PR，同时说明 PR 既包含说明更新，也包含新的发行商辅助函数基础：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 将开始查找议题并创建 PR。
5. 系统提示 **Allow** Copilot 代表你执行 GitHub 操作时，先审查命令，再酌情选择 **Allow**。
6. PR 创建后，使用以下提示词让 Copilot 合并 PR 并将分支切回 `main`：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 系统提示 **Allow** Copilot 代表你执行 GitHub 操作和 shell 命令时，先审查命令，再酌情选择 **Allow**。

现在，你已借助 GitHub Copilot 创建并合并了拉取请求。

## 总结与后续步骤

你探索了 Copilot 如何读取项目说明文件，并在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示词，观察 Copilot 在现有说明的指导下生成什么内容。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级规范。
- 再次发送相同提示词，查看建议的代码如何遵循新规范。
- 将说明更新和辅助函数基础提交到 `main`，以便下一练习基于这些内容开展工作。

接下来，使用这些说明，让 Copilot 在[智能体模式][next-lesson]中跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更优 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义说明][personal-instructions]
- [Awesome Copilot：说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
