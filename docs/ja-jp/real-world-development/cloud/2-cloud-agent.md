---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織は、未解決のセキュリティ問題、更新が必要なレガシーコード、バックログに残った機能要望など、技術的負債を抱えています。GitHub Copilot クラウドエージェントは、コードの更新や機能追加などを自律的に実行し、完了後に人がレビューできるドラフト PR を作成します。時間のかかる作業を委任し、開発者がより大きな課題に集中できます。

この演習では、コード生成環境のカスタマイズ、安全な操作、範囲の明確な issue の重要性、Copilot への issue の割り当てを学びます。

## シナリオ

Tailspin Toys では、最初のサイトを開発した委託先がドキュメントを残していないため、エクスポートされた関数に TSDoc の doc コメントを追加したいと考えています。また、各ゲームの詳細ページに同じカテゴリの関連ゲームを表示し、デザインチームが UX の受け入れテストをできるようにしたいと考えています。どちらの作業も優先順位が下がりがちなタスクであり、クラウドエージェントに割り当てるのに適しています。

## GitHub Copilot クラウドエージェントの紹介

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者のようにバックグラウンドで作業できます。たとえば [GitHub issue を Copilot に割り当て][assign-issue]ると、Copilot はドラフト PR を作成し、環境を準備してタスクに取り組みます。作業中または完了後にセッションを確認でき、レビューできる状態になると PR で通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。作業の検討を省略できるわけではありません。単純に見える操作にも複雑さがあるため、[クラウドエージェントに依頼するタスクの範囲][cloud-agent-best-practices]を明確にしてください。AI ペアプログラマーとして、段階的に作業し、学び、試し、改善します。生成 AI を加えてもソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

以前の演習では、カスタム指示と Copilot への影響を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、クラウドエージェントに作業を割り当てる前に、リポジトリの指示ファイルを確認します。

- `.github/copilot-instructions.md` の **Code standards** を確認し、TypeScript の規約と TSDoc doc コメントに注目します。
- `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` フロントマターが `**/*.test.ts` に適用されることを確認します。

次のセクションで `Code lacks documentation` issue を割り当てるとき、作成される PR に指示ファイルの TSDoc、TypeScript 規約、コメントヘッダーが反映されます。後の演習で変更をレビューします。

## クラウドエージェント用の開発環境を準備する

Copilot は作業時に GitHub Actions を使います。`.github/workflows/copilot-setup-steps.yml` の[セットアップワークフロー][setup-workflow]で必要なツールや依存関係を準備できます。このラボでは、Node.js、プロジェクト依存関係、E2E テスト用ブラウザーバイナリ、SQLite データベースのマイグレーションと初期データ投入があらかじめ設定されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な最低限の権限を設定します。Copilot の操作には Copilot 専用のトークンが付与されます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro と Drizzle/libSQL で構成されています)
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

      # ビルドとテストでデータを利用できるよう、ローカル SQLite データベースをマイグレーションして初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

このワークフローには `copilot-setup-steps` という単一のジョブがあります。Copilot が PR 作業を始める前に GitHub Actions で実行されます。`workflow_dispatch` トリガーにより、**Actions** タブから手動実行して動作を確認できます。

## ドキュメントを追加する

多くのプロジェクトでは、ドキュメントが古いか不足しています。こうした技術的負債は生産性を下げ、コードの保守や新しい開発者の参加を難しくします。ドキュメント作成は Copilot に依頼しやすいタスクです。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択して、新しい issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Copilot に issue を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細画面](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの、新しく作成されたプルリクエスト (PR) を開きます。一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が作成したタスクリストが表示されます。

> [!NOTE]
> Copilot が環境を作り、ワークフローを実行し、プロジェクトを分析して計画を立てるため、PR にタスクリストが表示されるまで数分かかる場合があります。

13. タスクリストと、Copilot が完了しようとしている作業を確認します。
14. PR のタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッション画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するために、ブラウザーの画面を更新する必要がある場合があります。

16. ライブセッションをスクロールし、Copilot がコードを調査して状況を理解し、計画を考えてコードを作成する様子を確認します。

数分かかる場合があります。Copilot クラウドエージェントの主な利点は、非同期にタスクを実行し、別の作業に集中できることです。もうひとつのタスクをクラウドエージェントに割り当ててから、アプリに機能を追加する作業を始めましょう。

## ゲーム詳細ページに関連ゲームを追加する

デザインチーム向けの関連ゲーム機能もクラウドエージェントに依頼します。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

    ![Copilot に issue を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を始めたことを示す 👀 が issue の最初のコメントに表示されます。

![issue に取り組んでいることを目の絵文字で示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。クラウドエージェントはソフトウェアエンジニアのように動作するため、常に監視する必要はありません。完了後にレビューします。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot クラウドエージェント][copilot-agents]に issue を割り当て、非同期で作業させる方法を学びました。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などを依頼できます。環境のカスタマイズ、安全な操作、範囲の明確な issue、Copilot への割り当ても確認しました。

クラウドエージェントに作業を任せ、次はカスタムエージェントを作成して利用します。[MCP サーバー][cloud-agent-mcp]とカスタム指示もクラウドエージェントで利用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [クラウドエージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
