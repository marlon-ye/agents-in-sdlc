---
title: "レッスン 7 - QA エージェントを作成して使う"
description: "issue の要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP でブラウザーからフィルタリング機能を確認しました。これらを、明確な QA プロセスを持つカスタムエージェントにまとめます。

このレッスンでは、カスタムエージェントと指示・スキル・MCP ツールの連携を確認し、再利用可能な品質保証プロファイルを作成してレビューし、フィルタリング issue に照らした結果を確認します。

## シナリオ

Tailspin Toys は、プルリクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト範囲、ブラウザーでの動作を一貫してレビューしたいと考えています。カスタムエージェントが QA プロセスをまとめ、再利用可能なレポートを作成します。

## カスタムエージェントとは

カスタムエージェントは、目的、指示、利用できるツールを Markdown プロファイルで定義する、Copilot の特化版です。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

各カスタマイズは異なる役割を持ちます。リポジトリの指示はチーム標準を示し、`quality-checks` スキルは繰り返し実行するチェックをまとめ、Playwright MCP はブラウザーツールを提供します。QA プロファイルは、それらを使って要件を評価し、結果を報告するよう Copilot に指示します。

## QA プロファイルを作成する

機能の PR を作成する前に、QA のチェック項目と制約を定義するプロファイルを作成します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. 既定のエージェントに、次のプロファイルを作るよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

作成したエージェントを使う前に、意図した QA の流れと制約が記載されていることを確認します。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. フロントマターを確認します。`description` は必須です。`name` は省略可能ですが、表示名として設定できます。
3. 要件から始め、リポジトリの指示に従い、`quality-checks` スキルと Playwright MCP を使うよう指定されていることを確認します。
4. 根拠を示すこと、実装コードを変更する前に確認を求めること、コミットや PR 作成を行わないことを確認します。
5. 不足や制約の誤りがあれば、続行する前に既定のエージェントに修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトのエージェントを読み込みます。プロファイルを作成した後、フィルタリングの会話を再開し、QA を選択して issue と計画のコンテキストを使います。

1. 次のコマンドでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成直後のエージェントは一覧に表示されない場合がありますが、上記コマンドで有効にできます。

2. 次のプロンプトを送信します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を行います。
4. 完了したらレポートを確認します。

## まとめと次のステップ

再利用可能な専門エージェントを追加し、その作業をレビューしました。次は、実装、スキルの更新、QA プロファイル、テストをまとめて[機能 PR を作成し、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用のカスタムエージェントを作成する][create-agents]
- [カスタムエージェントの構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
