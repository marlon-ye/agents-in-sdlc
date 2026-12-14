---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、指示、ベストプラクティス、コーディングパターン、専門知識を指定します。たとえば [WCAG][wcag] に準拠するアクセシビリティエージェント、安全なコーディングを支援するセキュリティエージェント、一貫したテストを支援するテストエージェントを作れます。

カスタムエージェントは、プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAML フロントマターと、動作や専門知識、指示を記載する Markdown プロンプトが必要です。

### カスタムエージェントとエージェントスキルの違い

[エージェントスキル][agent-skills-concept]とカスタムエージェントには共通点があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を指示します。端的に言うと、**カスタムエージェントは作業者、スキルはツール**です。

カスタムエージェントは独自のコンテキストウィンドウを持ち、スキルや他のエージェントをオーケストレーションします。このラボのアクセシビリティ用エージェントは、ガイドラインに沿ってサイトをレビュー・更新し、プルリクエストワークフローやテスト実行のスキルを呼び出すこともできます。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディングサイトを使えるように取り組んでいます。現在のダークテーマはテキストと背景色のコントラストが十分でなく読みにくい、というフィードバックを受けました。デザインチームは、利用者が切り替えられるハイコントラストモードの実装を希望しています。

この演習では、既存のアクセシビリティ用カスタムエージェントを確認し、Copilot Chat で使ってハイコントラストモードを実装します。

## アクセシビリティ用カスタムエージェントを確認する

Exercise 3 のフィルタリング PR と分けるために、Codespace に戻り、`main` からアクセシビリティ用のブランチを作成します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドがある YAML フロントマターを確認します。

> [!CAUTION]
> `name` と `description` はカスタムエージェントに必須のフロントマターです。

3. アクセシブルなサイトのコード生成時の責任、アクセシビリティのベストプラクティス、HTML・CSS・JavaScript のコード例、よくある問題を確認します。

## Copilot Chat でカスタムエージェントを使う

VS Code では、`.github/agents` にある各カスタムエージェントが Copilot Chat ビュー下部のエージェント一覧に表示されます。選択すると、そのエージェントの指示とツールに基づいた会話になります。

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。

1. Chat ビューのエージェント一覧で **Agent** を選択します。

   ![Chat ビューのエージェント選択メニューを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)
2. チャット下部のエージェント一覧を開きます。既定では **default** が選択されています。
3. **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを調査して変更を提案し、プロジェクトファイルを編集します。編集ごとにファイルパスと差分が表示されます。
6. エージェントが編集したファイルに合わせて **Files changed** の一覧が更新されます。

> [!NOTE]
> 実際のリポジトリを変更するため、数分かかることがあります。作業中に Astro コンポーネント、CSS、関連テストなどが更新されます。

次の演習では、進行中の作業をレビューし、追加の指示を送ります。

## まとめと次のステップ

GitHub Copilot のカスタムエージェントは、特定のタスクや分野に特化した AI アシスタントです。チームの専門知識や標準を再利用可能にして、Copilot の作業を案内できます。

カスタムエージェントの定義方法と、Copilot Chat のエージェントモードで使う方法を学びました。次は[エージェントの作業を監視して方向付け][next-lesson]、変更をレビューし、同じセッションにライトモードの切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
