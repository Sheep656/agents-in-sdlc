---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

使用 GitHub Copilot Agent 模式时，它会自主探索代码库、提出更改、编辑文件并运行命令。由于这些工作会实时在本机进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以直接在编辑器中查看每个差异、接受或拒绝单项更改，并通过后续提示词引导对话、完善或扩展工作。

本练习将介绍如何：

- 实时监控无障碍智能体的工作。
- 审查并接受建议的文件编辑。
- 在会话过程中引导智能体，让它在高对比度之外添加浅色模式切换开关。

## 场景

[练习 4][previous-lesson]中的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队又提出了一个请求：他们希望为觉得默认主题太暗的用户添加浅色模式切换开关。你将引导现有会话扩展工作，而不是从头开始新对话。

## 监控 Copilot 进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会以内联方式显示差异和 **Keep** / **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天内容，查看每次工具调用。你会看到文件读取、文件编辑以及它请求运行的终端命令。
3. 智能体提出文件编辑时，聊天中会显示差异：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让智能体重新尝试。
4. 也可以打开 Chat 顶部的 **Files changed** 指示器，查看智能体在本会话中修改的完整文件列表。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你信任的命令。

5. 等待智能体完成高对比度模式。它会显示一条总结所做更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已就绪，现在扩展同一对话，添加浅色模式切换开关。由于继续使用同一 Chat 会话，智能体会保留先前工作的上下文，包括修改的组件、使用的样式方案和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示词：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从之前的工作继续，探索已有更改并提出浅色模式相关修改。
3. 和高对比度模式一样，逐项审查新更改。对每项差异使用 **Keep** 或 **Undo**。
4. 如果智能体的方向不符合预期，例如试图以你不喜欢的方式重构切换 UI，可以通过 Chat 输入框旁边的 **Stop** 按钮停止它，然后发送澄清的后续消息。

> [!TIP]
> 与其从头开始，不如在会话进行中继续引导。通过后续提示词要求调整（“简化 CSS，改用 CSS 变量，避免重复选择器”）、纠正方向（“不要添加第三个开关，把浅色模式整合进现有设置面板”），或扩展范围（“为两个开关添加键盘快捷键”）。

## 审查工作集

提交更改前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看所有已更改文件。应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改文件并查看差异。确认其中体现了自定义智能体提供的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML 和通过本地存储持久化设置。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结与后续步骤

你已使用 Copilot Chat Agent 模式监控并引导正在进行的会话，审查每项文件编辑、接受或拒绝更改，并在不丢失上下文的情况下发送后续提示词来扩展工作。

本课中，你了解了：

- 实时监控智能体工作。
- 接受或拒绝单项文件编辑。
- 使用后续提示词引导正在进行的会话。

下一课将发布无障碍功能并审查本地自定义智能体在实验期间的工作。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用 Agent 模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代优化 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
