---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几课中，你已让 Copilot cloud agent 处理三个任务，改善用户体验并添加功能。cloud agent 虽然可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有已创建开放拉取请求 (PR) 的智能体任务、了解它们执行的操作，还可以引导正在进行的会话。

在本课中，你将：

- 探索智能体页面，监控 cloud agent 任务。
- 引导正在进行的会话，请求添加功能。

## 场景

团队在请智能体创建高对比度模式后，意识到也可以同时添加浅色模式。由于已经在更新网站样式并添加切换功能，将其一并实现很合理。现在引导智能体，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到你分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择正在运行的任务，查看 Copilot 已执行的工作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 的工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各项步骤。

> [!NOTE]
> 具体步骤会因 Copilot 当前的工作状态和采用的方法而异。

4. 还要查看右侧显示的 PR 面板，以便监控 PR 和更改的文件。

## 引导 cloud agent

了解当前活动任务后，要求 Copilot 在实现高对比度模式时，也添加浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示已完成设置并开始工作。此时会出现类似下方的消息。
3. 在 **Copilot 工作时引导当前会话（Steer active session while Copilot is working）** 对话框中输入以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中的 cloud agent 任务，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

Copilot 会继续处理更新后的任务！发送消息时，它可能正在执行某个步骤；完成该步骤后，会将新请求加入工作流程。

和之前一样，这需要几分钟。等待时可以停下来回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面——这是监控和引导 GitHub Copilot cloud agent 任务的中心位置。借助此任务控制中心，可以跟踪所有正在进行和已完成的任务、审查工作，也可以在会话进行中重定向任务或补充指导。

你学习了以下内容：

- 使用任务控制中心和智能体页面监控 cloud agent 任务。
- 重定向正在进行的会话以请求添加功能。

Copilot 正在完成无障碍功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
