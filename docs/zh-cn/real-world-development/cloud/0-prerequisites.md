---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot cloud agent 练习前，需要先做好准备。你将创建 Tailspin Toys 存储库的副本，并启动一个可用于编辑说明文件和审查 cloud agent 工作成果的 [codespace][codespaces]。

## 设置实验存储库

要创建用于本实验的代码副本，请从[模板][template-repository]创建一个实例。新实例会包含实验所需的所有文件，你将在后续练习中使用它。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面上选择 **使用此模板（Use this template）**，创建自己的存储库副本。然后选择 **创建新存储库（Create a new repository）**。

   ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你参加的是 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可以在你拥有 GitHub Copilot 访问权限的组织中创建新存储库。

   ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下创建的存储库路径（**organization-or-user-name/repository-name**），稍后会在实验中使用。

## 创建 codespace

接下来，你将使用 codespace 完成本实验中的练习。

[GitHub Codespaces][codespaces] 是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，支持多种编程语言、扩展和工具。

1. 打开刚创建的存储库。
2. 选择绿色的 **代码（Code）** 按钮。

   ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **代码空间（Codespaces）** 选项卡，然后选择 **+** 按钮创建新的 Codespace。

   ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 需要几分钟，但仍比手动安装所有服务快得多！等待时可以探索 GitHub Copilot 的其他功能，接下来会介绍这些内容。

> [!CAUTION]
> 后续练习还会返回此 codespace。目前请将它保留在浏览器选项卡中。

> [!NOTE]
> 本研讨会可在 codespace 或本地 [dev container][dev-containers] 中运行。两种环境都已预装顺利完成课程所需的软件和依赖项。如果想在本地运行，请在 VS Code 中打开克隆的存储库，并在出现提示时选择 **在容器中重新打开（Reopen in Container）**。VS Code 将构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验存储库的副本，并开始创建后续编写代码时要用的 codespace。

## 下一步

接下来，为 cloud agent 添加自定义说明。继续学习[练习 1 - 自定义说明][next-lesson]。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建存储库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
