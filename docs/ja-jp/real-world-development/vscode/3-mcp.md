---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルタリング機能を作成しました。プルリクエストを作成する前に、ブラウザーで動作を確認します。**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、Model Context Protocol (MCP) と MCP サーバーによるツールの追加方法、Playwright MCP サーバーのワークスペースへの追加方法、ブラウザーでの手動テストの依頼方法、ブランチの公開と PR の作成方法を学びます。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外部にあるツールを使えると、さらに強力になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスと通信するための標準です。

![エージェントモードとコンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールの関係を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部ツールやサービスとリアルタイムに通信できます。最新情報を取得したり、ツールを使って利用者に代わって操作を実行したりできます。

MCP サーバーは AI エージェントと外部ツールの間の橋渡しをし、通信を管理します。各 MCP サーバーは、エージェントが利用できる異なるツールとリソースを提供します。

代表的な MCP サーバーには、GitHub リポジトリ、issue、プルリクエストを管理する API にアクセスできる **[GitHub MCP Server](https://github.com/github/github-mcp-server)** と、Playwright を使ったブラウザー自動化を提供する **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)** があります。MCP エコシステムの発見や貢献には [MCP レジストリ](https://github.com/mcp)も利用できます。

> [!CAUTION]
> MCP サーバーは他の依存関係と同様に扱ってください。利用前にソースコードと発行元を確認し、セキュリティへの影響を検討します。信頼できるサーバーだけを使い、機密リソースや操作へのアクセス許可は慎重に付与してください。

## MCP の構成を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで使う MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーが次のように設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはテンプレートに含まれています。前の演習で Copilot が issue のバックログを読めたのはそのためです。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルへのインストールは不要です。VS Code は HTTP 経由で接続し、初回利用時に GitHub 認証を行います。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]を追加すると、Copilot が操作できるブラウザーを利用でき、機能のテストに役立ちます。

1. `.vscode/mcp.json` の `github` の隣に `playwright` エントリを追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` はローカルサーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行するオプションです。デスクトップ環境がない Codespace ではこれが必要です。

> [!NOTE]
> Tailspin Toys では E2E テストに Playwright を使うため、必要なブラウザーは通常インストール済みです。ブラウザーがないと Copilot が報告した場合は、`npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて**起動します。Copilot がサーバーのツールを初めて使うときにサーバーが起動し、信頼するか確認されます。

1. `.vscode/mcp.json` で `playwright` エントリの上に表示される **Start** を選択し、サーバーを起動して設定を確認します。
2. 信頼を求められた場合は、設定を確認してサーバーを信頼するよう選択します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot がツールを使うときに VS Code が起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot がブラウザーを操作できます。ページを開き、移動し、フィルターを適用して結果を読み取り、内容をまとめます。会話を離れずに機能を確認できます。

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を参照します。ラベル付きのボタン、リンク、リスト項目などの構造化された要素を使ってエージェントが判断します。そのため、機能確認と同時に簡単なアクセシビリティ確認もできます。

サーバーを接続してアプリを起動した状態で、Copilot に次のテストを依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。issue の受け入れ条件と照らして確認します。問題がある場合は、質問を追加するか、プルリクエストを作成する前にコードの修正を依頼します。

> [!NOTE]
> テストには `http://localhost:4321` でアプリが実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。初回利用時にブラウザーのダウンロードが必要となることがあります。ブラウザーがないと報告された場合は `npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能の動作を確認したので、チームのレビューに向けて PR を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動して、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージングします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![変更内容を表示する Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

PR は github.com や GitHub CLI から作成できますが、Copilot に依頼して関連 issue を見つけ、PR と関連付けてもらいましょう。

1. Copilot Chat パネルに移動し、**New Chat** を選択します。
2. GitHub ツールを使えるよう、エージェント一覧で **Agent** を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を集めて操作を行う際に、必要に応じて **Continue** を選択します。初めて GitHub ツールを使う場合は GitHub 認証を求められることがあります。
5. Copilot が issue を探し、PR を作成する様子を確認します。
6. Copilot が作成したリンクから PR を確認します。**まだマージしないでください**。

## まとめと次のステップ

MCP の概要とサーバーで Copilot にツールを追加する方法を学び、Playwright MCP サーバーをワークスペースに追加して、ブラウザーでフィルタリング機能をテストしました。その後、ブランチを公開し、PR を作成しました。

MCP サーバーで機能を**テスト**しました。Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティレビューなど、特定のタスクを効率化する[カスタムエージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
