---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan で方針を合意し、Autopilot で issue に基づくフィルタリングを実装し、結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小さな機能を追加しましたが、大きな変更には、より体系的なプロセスが必要です。GitHub Copilot CLI は既存の開発フローに沿って動作し、要件に合うものを正しい方法で構築できるよう支援します。このレッスンでは、issue から機能を実装し、コードの妥当性と動作を確認して、プロジェクトにマージするエージェント主導の開発を始めます。

> [!NOTE]
> 機能開発のレッスンでは、同じ会話とブランチを使います。実際にはファイルの種類ごとにブランチや PR を分けることもありますが、ここでは主な概念に集中するため手順を簡略化しています。

このレッスンでは、GitHub issue から Copilot の会話を始め、Plan モードで要件を決め、Autopilot モードで機能を実装し、コードをレビューして、ポート転送したブラウザーで手動検証します。

この後、リポジトリの指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP 検証と QA エージェントを追加して機能の PR を作成します。

## シナリオ

Tailspin Toys のカタログが増え、利用者がカテゴリと publisher でゲームを絞り込めるようにしたいと考えています。バックログの issue には機能が記載されていますが、カテゴリを組み合わせる方法など、実装前に合意すべき詳細があります。Plan モードで方針を決め、範囲を限定した実装を Autopilot に任せます。

## 背景

AI コーディングエージェントを開発に取り入れても、基本は変わりません。一般的な開発フローは次のとおりです。

1. 作業内容を記載した issue から始めます。
2. 実装計画を立てます。
3. コードを作成してレビューします。
4. テストを実行します。
5. 新機能を手動で検証します。
6. プルリクエスト (PR) を作成します。
7. レビューと CI の成功後にマージします。

> [!NOTE]
> 詳細な手順はチームや組織によって異なりますが、多くはこの流れを基本にしています。

この標準的な進め方に従うことで、AI が生成したコードが要件を満たし、手作業のコードと同じレビューを受けるようにできます。

## 会話モード

**会話モード**は、エージェントがどこまで自律的に作業するかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> でモードを切り替えます。

- **Interactive**: エージェントが変更を提案し、次の操作の前に入力を待ちます。
- **Plan**: エージェントが計画を作成します。プロジェクトファイルは編集できません。
- **Autopilot**: エージェントがコードを書き、テストを実行して、タスクが完了するまで反復します。

まず Plan モードで計画を確認し、その後 Autopilot で実装します。

## issue から始める

1. Codespace に戻ります。停止している場合は再起動します。
2. star-rating PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、作業ブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** を選択します。
9. <kbd>C</kbd> を押して issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトに `#7` (または同様の番号) が追加されます。`#` を使うと GitHub issue や PR をコンテキストに含められます。

## フィルタリング機能を計画する

計画を立てると、Copilot に実装を依頼する前に機能の方針を決められます。複雑なタスクでは特に有効です。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替え、プロンプト下に **Plan** と表示されていることを確認します。
2. issue 参照の後に次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調べて計画を作成します。フィルターの動作について質問された場合は、希望に応じて回答してください。計画ができたら <kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) で展開し、内容を確認して、決定と異なる箇所の修正を依頼します。

## Autopilot を承認する

計画を確認したら実装に進みます。Autopilot はタスクが完了したと判断するまで処理を反復します。

1. **計画を承認して Autopilot で実装 (推奨)** (またはインストール済みバージョンにある同等の選択肢) を選択します。
2. プロンプト下に **Autopilot** と表示されていることを確認します。
3. Copilot が計画に従ってコードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が始まることがあります。必ず計画を先に確認してください。依存関係が不足している、またはポートが競合していると報告された場合は、検証を完了とする前にセットアップの問題を解決します。

## 実装をレビューして検証する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> で Interactive モードに切り替え、**Plan** や **Autopilot** ではないことを確認します。
2. `/diff` を入力し、フィルタリング機能とテストを確認します。
3. issue と計画で決めた内容に照らして変更をレビューします。
4. <kbd>Esc</kbd> を押して差分表示を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に修正を依頼します。

## 新機能を試す

1. Copilot に次のプロンプトを送り、アプリを起動します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が利用可能になったら **Open in Browser** を選択します。
3. 計画で決めたカテゴリ・publisher フィルターと組み合わせを試します。
4. リセット動作と該当結果がない場合の動作を確認します。
5. Codespace に戻り、Copilot が起動した開発サーバーを停止するよう依頼します。

## まとめと次のステップ

会話モードを使い分けて機能を作成し、レビューしました。次は[カスタム指示を使って][next-lesson]、コードが文書化された慣行に従うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
