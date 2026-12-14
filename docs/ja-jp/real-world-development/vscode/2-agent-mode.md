---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さなアプリ更新でも、複数ファイルの編集やテスト実行が必要になることがあります。必要なファイルを探し、変更し、テストし、問題を修正する作業を繰り返す代わりに、Copilot エージェントモードを使えます。

エージェントモードは IDE 内で自律的に作業します。プロジェクト構成を調べ、必要なファイルを更新し、テストを実行し、見つかった問題を修正します。

> [!NOTE]
> エージェントモードとクラウドエージェントは異なる体験です。エージェントモードは IDE 内で即座にフィードバックを得ながら作業します。クラウドエージェントはチームメンバーのように非同期で動き、issue とプルリクエストを通じてやり取りします。

この演習では、エージェントモードがプロジェクトを調べ、UI とデータ層にまたがる機能を実装する方法、生成された変更とテストをレビューする方法を学びます。

## シナリオ

ゲームの一覧をカテゴリや publisher で絞り込めるようにします。前の演習では publisher helper を追加しました。ここでは、残りのデータ層、UI、テストを Copilot エージェントモードで完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。これはボードゲーム向けクラウドファンディングサイトです。ゲーム一覧と詳細を表示する単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは Drizzle ORM を使ってローカル SQLite データベースを直接参照し、別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、インタラクティブな機能は標準 DOM API を使う小さな Astro `<script>` で実装します。

### Web サイトを起動する

1. 前の演習の後で `main` に戻っていることを確認し、Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) でターミナルを開きます。
3. 作業用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro サーバーの準備ができると、`http://localhost:4321` が表示されます。起動中のターミナルをそのままにします。

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレスを、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択してサイトを開きます。Codespace では `http://localhost:4321` が `https://<your-codespace-name>-4321.app.github.dev/` に自動転送されます。

### Web サイトを確認する

ホームページには、ボードゲームのタイトル、画像、説明が一覧表示されます。ゲームを選択すると、タイトル、説明、publisher、カテゴリなどを含む詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。

テンプレートからプロジェクトを作成したときに、issue のバックログも自動で作成されています。Copilot に一覧を表示してもらいましょう。

1. Chat ビューのエージェント一覧から **Agent** を選択します。エージェントモードは変更を計画・実装し、ターミナルコマンドやツールを実行します。

   ![Chat ビューのエージェント選択メニューを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)
2. 利用可能なモデルから **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。手順では、出力の一貫性を高めるために制作時に使った Claude Sonnet 4.5 を例示しています。LLM は確率的に動作するため、結果が異なる場合があります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使うことがありますが、タスクは完了できるはずです。

3. Copilot に次のプロンプトを送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して issue 一覧を取得するコマンドを実行します。
5. issue の一覧と、利用者にとって有益だと Copilot が考える順に優先度を確認します。

## 指示ファイルを確認する

コード生成を依頼する前に、Copilot にコンテキストを与える `.github/instructions/ui.instructions.md` を確認します。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャの概要、コンポーネント設計・テスト容易性・アクセシビリティの原則、Astro、Tailwind CSS、Drizzle などのファイル別指示へのリンクを確認します。

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクトファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用し、複雑な内容を分割して、例やテンプレートを Copilot に示せます。

## フィルタリング機能を実装する

フィルタリングには、`src/lib/` のデータ層ロジック、動作を確認するテスト、ゲーム一覧ページの UI が必要です。テストに合格してから変更をマージします。

1. Copilot の会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューで **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 issue に基づいて実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データ層ヘルパー、UI、テストを特定して変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトファイルを調べる様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行を行います。タスクの複雑さによって数分かかることがあります。作業中はエディターに **Keep** と **Undo** が表示される場合があります。完了後に変更全体を確認できるため、進行中に選択する必要はありません。

7. Copilot の指示に従い、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインに表示された、テスト実行を確認するダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したりテストが失敗したりしても問題ありません。Copilot は実装とテストを繰り返し、タスクを完了してエラーがなくなるまで確認します。

   ![Copilot エージェントモードの完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. ブラウザーでサイトを開き、新機能を試します。
11. 動作とコードを確認したら、Copilot Chat の **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェントモードを使い、Tailspin Toys に機能を追加しました。UI とデータ層にまたがる機能の実装、関連ファイルの調査と協調した変更、マージ前の変更とテストのレビューを学びました。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### 発展演習 — ページネーションを実装する

ゲームが増えた場合に備え、学んだ方法でページネーションを実装するよう Copilot に依頼してみましょう。既存の指示ファイルなどのベストプラクティスに従い、ページサイズを利用者が選択するか固定値にするかを決め、求める実装に必要な情報をプロンプトに含めます。必要に応じて Copilot に追加の指示とコンテキストを与えて改善します。

## リソース

- [Copilot の Ask、Edit、Agent モードの役割と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
