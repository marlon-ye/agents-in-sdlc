---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または構成し、ブラウザーでフィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスとの連携、Copilot が使う自動化の追加などが必要です。MCP サーバーを使うと、Copilot CLI に組み込まれていないツールやサービスを利用できます。

このレッスンでは、Model Context Protocol (MCP) と Copilot CLI での利用方法を学び、Playwright MCP サーバーを追加し、エージェントにブラウザーでフィルタリング機能を確認してもらいます。

## シナリオ

ユニットテストや E2E テストは重要ですが、UI の変更を検証するには実際に操作する必要があります。Copilot に利用者と同じようにサイトを操作させ、変更が期待どおりに動作する確度を高めます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] を使うと、AI エージェントは外部ツールやサービスと通信し、最新情報を取得したり、利用者に代わって操作を実行したりできます。MCP サーバーはエージェントと外部ツールの橋渡しをし、利用可能なツールとリソースを提供します。

代表例として、GitHub リポジトリ、issue、プルリクエストを管理する API にアクセスできる **[GitHub MCP Server][github-mcp]** と、Playwright によるブラウザー自動化を提供する **[Playwright MCP Server][playwright-mcp-server]** があります。GitHub は MCP エコシステムの発見と貢献に使える [MCP レジストリ][mcp-registry]を提供しています。

> [!CAUTION]
> MCP サーバーは他の依存関係と同様に扱ってください。利用前にソースコードと発行元を確認し、セキュリティへの影響を検討します。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は、Copilot が利用者と同じように Web サイトを操作できるよう追加します。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、セットアップを省略して次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力して MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. サーバーの種類が **STDIO** であることを確認し、<kbd>Enter</kbd>、続いて <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) でサーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを閉じます。

## Playwright で機能を確認するよう Copilot に依頼する

前の手順では、機能の動作を手動で確認しました。今度は Copilot に Playwright MCP サーバーを使って同じ確認をしてもらいます。

1. 次のプロンプトを送信します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 多くの場合、Copilot は MCP サーバーを自分で選べるため、指定しなくても実行できます。使うツールを明示すると、結果の一貫性を高められます。

2. Copilot がブラウザーで機能を確認する手順を実行する様子を見ます。
3. 報告を読み、すべて期待どおりに動作することを確認します。

Copilot はサーバーを起動し、Playwright で Web サイトを操作し、作業後にサーバーを停止して結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP サーバーを使って、実際のブラウザーで機能を確認しました。次はスキルとブラウザーツールを組み合わせる [QA カスタムエージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
