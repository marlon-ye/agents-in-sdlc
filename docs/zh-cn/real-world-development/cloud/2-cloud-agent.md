---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都要应对技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot cloud agent 可以自主执行更新代码、添加功能等任务。完成后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给智能体，加快开发流程，让开发人员专注于更重要的工作。

本课将使用 Copilot cloud agent 探索以下内容：

- 自定义代码生成环境。
- 确保操作安全执行。
- 明确限定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些需要处理的技术债务。最初受聘开发网站的承包商没有留下合适的文档，事实上几乎完全没有文档。首先，团队希望为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验。他们想在每款游戏的详情页显示相关游戏，也就是相同类别的其他游戏，让用户可以继续浏览。现在不需要完善的实现，只需要一个可用于用户体验验收测试的版本。此需求目前受阻，但其他 issue 的优先级更高。

这两类任务很容易被不断推迟，适合分配给 Copilot cloud agent。它可以异步处理任务，让开发人员先处理其他工作，之后再回来审查 Copilot 的成果。

## 了解 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像开发人员一样在后台执行任务。可以通过多种方式与它协作，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置工作环境并开始处理任务。你可以在会话进行中或完成后查看详情。建议方案准备好供审查时，它会在拉取请求中提及你。

## 明确限定任务范围的重要性

GitHub Copilot 并非魔法——使用它并不能省去思考。即使看似简单的操作，深入分析后也会发现复杂性，因此请[谨慎限定交给 Copilot cloud agent 的任务范围][cloud-agent-best-practices]。把它当作 AI 结对程序员：分阶段工作、学习、尝试并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

前面的练习介绍了自定义说明及其如何引导 Copilot。如果已经完成自定义说明练习，就会看到 `.github/copilot-instructions.md` 的作用；如果还没看过，现在可以快速浏览。将工作分配给 Copilot cloud agent 前，先只读查看存储库中已有的说明文件，稍后便能观察其影响。

在 GitHub Web UI 或正在运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md`：查看 `applyTo` frontmatter，注意这些说明适用于 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给 cloud agent 时，请留意拉取请求中的 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自上述说明文件，后续练习审查 PR 时还会再次讨论。

## 为 Copilot cloud agent 设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，确保环境就绪。将任务分配给 Copilot 时也是如此，因为它的工作方式类似软件工程师。

Cloud agent 使用 [GitHub Actions][github-actions] 作为工作环境。可以通过在 `.github/workflows/copilot-setup-steps.yml` 中创建[专用设置工作流][setup-workflow]来自定义环境，让它在开始工作前运行，以便访问所需开发工具和依赖项。实验已预先配置此工作流，以确保流程顺利并提供学习机会。它会为单体 Astro 应用安装 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅授予步骤所需的最低权限。Copilot 会获得自己的操作令牌。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果不克隆，步骤完成后 Copilot 会自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（应用现为 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试能够使用数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件与其他 GitHub 工作流类似，但有几个关键点：

- 它包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许你在存储库的 **操作（Actions）** 选项卡中手动运行工作流，以便验证工作流，而不必等待 Copilot 启动它。

## 添加文档

大家都知道文档的重要性，但许多项目的文档已经过时或根本缺失。这类技术债务常常无人处理，会拖慢工作效率、增加代码库维护难度，也让新开发人员更难加入团队。Copilot 擅长生成文档，因此非常适合将这类 issue 分配给 Copilot cloud agent。它会在后台生成所需文档，稍后的一课会回来审查成果。

1. 在新浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **议题（Issues）** 选项卡。
3. 选择 **新建议题（New issue）** 打开新 issue 对话框。
4. 选择 **空白议题（Blank issue）**。
5. 将 **标题（Title）** 设置为 `Code lacks documentation`。
6. 将 **说明（Description）** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **创建（Create）** 创建 issue。
8. 在右侧选择 **分配给 Copilot（Assign to Copilot）** 打开分配对话框。

   ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **分配（Assign）**。

   ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **拉取请求（Pull Requests）** 选项卡。
11. 打开新创建的拉取请求 (PR)，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项可能需要几分钟才会出现在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看待办事项及 Copilot 将执行的任务。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **查看会话（View session）** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新后的状态指示器。

16. 浏览实时会话，观察 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定方案，以及编写代码。

此过程可能需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让我们能专注于其他工作。接下来会利用这一点：再分配一项任务给 Copilot cloud agent，然后继续为应用编写新功能。

## 在游戏详情页添加相关游戏

如前所述，GitHub Copilot cloud agent 的优势之一是能够拆分工作：你可以专注于一项任务，而它处理另一项任务。为设计团队添加相关游戏区域可能不会花很长时间，但这段时间仍可用于处理其他工作。现在将任务分配给 Copilot cloud agent。

1. 返回 github.com 上的存储库。
2. 选择 **议题（Issues）** 选项卡。
3. 选择 **新建议题（New issue）** 打开新 issue 对话框。
4. 选择 **空白议题（Blank issue）** 使用空白模板。
5. 将 **标题（Title）** 设置为 `Show related games on the game details page`。
6. 将 **说明（Description）** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **创建（Create）** 创建 issue。
8. 在右侧选择 **分配给 Copilot（Assign to Copilot）** 打开分配对话框。

   ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **分配（Assign）**。

不久后，issue 中的第一条评论旁边会出现 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！它的工作方式类似软件工程师，因此无需一直监控，完成后再审查即可。现在继续了解自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。可以将 issue 分配给 cloud agent，让它异步处理任务。你可以用 Copilot 处理技术债务、创建新功能，或协助将代码从一个框架迁移到另一个框架。

你探索了以下内容：

- 自定义代码生成环境。
- 确保操作安全执行。
- 明确限定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

Cloud agent 正在后台工作，现在可以开始创建和使用自定义智能体。[Copilot cloud agent 也支持使用 MCP 服务器][cloud-agent-mcp]，并可使用自定义说明；这些内容已在之前的模块中介绍。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
