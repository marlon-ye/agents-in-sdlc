---
title: "演習 5: GitHub Copilot の作業を改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的に、GitHub Copilot に複数のタスクを依頼しました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、高コントラストとライトモードによるアクセシビリティ改善を行いました。変更を確認し、必要に応じて Copilot にフィードバックを送りましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計や DevOps の基本は変わりません。生成コードをレビューし、通常の DevOps プロセスに従います。チーム全体でレビューを有効にする前に、Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認します。

## GitHub Copilot クラウドエージェントのセキュリティ

Copilot クラウドエージェントは非同期かつ自律的に作業するため、安全性を保つ制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みは作業ブランチに限定されます。
- GitHub Actions 内に一時的な作業環境を作成して実行します。
- GitHub Actions ワークフローの実行には、人による承認が必要です。
- MCP サーバーを含む外部リソースへのアクセスは、[既定で制限][agent-firewall]されています。

## 生成されたドキュメントをレビューする

最初に、コードへドキュメントを追加するために Copilot クラウドエージェントが作成したプルリクエスト (PR) を、GitHub.com の標準的な PR インターフェイスで確認します。

> [!NOTE]
> PR に Copilot のファイアウォールによるブロックが表示されることがあります。Copilot は MCP など外部リソースへのアクセスが既定で制限されているため、これは想定された動作です。[クラウドエージェントのファイアウォール][agent-firewall]は必要に応じてカスタマイズまたは無効化できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プルリクエスト一覧を開きます。
3. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が表示されます。完了するまで待ちます。数分かかる場合があります。

4. PR の準備ができたら **Files changed** タブを選択して変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 更新されたコードを確認します。TSDoc doc コメントやその他のドキュメントが追加されています。正確な変更内容は異なります。Exercise 2 で確認したカスタム指示に由来する TSDoc doc コメント、TypeScript 規約、コメントヘッダーにも注目します。
6. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちであることを示すインジケーターを確認します。
8. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されます。単一 Astro アプリのプロジェクトチェックが成功するまで待ちます。数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR ではコメントで **@copilot** をメンションし、Copilot に変更を依頼できます。PR のコメントやコードの行コメントを確認すると、Copilot は更新のために別のセッションを開始します。結果は確率的に変わるため、依頼内容に決まった形はありません。たとえば、各コードファイルにコメントヘッダーを追加する、TypeScript と Astro ファイルに TSDoc doc コメントを加える、Astro アプリ構成を説明する README を作成する、といった変更を依頼できます。

1. 上記の例などを参考に、コードベースで確認したいドキュメント更新を依頼するコメントを追加し、他のユーザーと同じように **@copilot** をメンションします。
2. **View Session** を選択して Copilot の作業を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選択して PR に戻ります。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業完了後、新しいコミットが PR に追加されたことを確認します。
5. **Files changed** タブを選択し、変更をレビューします。

必要に応じて改善を続けます。満足したらドラフト PR をレビュー可能な状態にし、`main` ブランチにマージします。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue のために Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成コードをレビューします。
5. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローが承認待ちであることを示すインジケーターを確認します。
7. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが追加されます。単一 Astro アプリのプロジェクトチェックが成功するまで待ちます。数分かかる場合があります。
9. **任意:** Codespace で Copilot のブランチをチェックアウトし、関連ゲーム機能を手動テストできます。`<branch-name>` を Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換え、Codespace のターミナルで次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

関連ゲーム機能が作成されました。PR の **Conversation** タブにコメントを追加すると、表示件数やコメントヘッダー、TSDoc doc コメントの追加などをさらに依頼できます。これらの指示はカスタム指示を更新する前に割り当てた issue に対する変更であることに注意してください。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタムエージェントが実装した機能を確認します。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 で追加を依頼したライトモードが含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が表示されます。Copilot が作業を完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して生成コードをレビューします。
5. 実装では次の点に注目します。
   - モード切り替え用の UI コンポーネント
   - 利用者の設定を保存するローカルストレージ
   - ハイコントラストとライトモードの CSS またはスタイル
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モードの切り替えを管理する JavaScript/TypeScript
6. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちであることを示すインジケーターを確認します。
8. ワークフローが承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されます。単一 Astro アプリのプロジェクトチェックが成功するまで待ちます。数分かかる場合があります。
10. **任意:** Codespace で Copilot のブランチをチェックアウトし、アクセシビリティ機能を手動テストします。`<branch-name>` を Copilot が作成したブランチ名に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリを起動し、ブラウザーでハイコントラストとライトモードを試し、ページを再読み込みしても設定が保存されることを確認します。

アクセシビリティ用カスタムエージェントが、ベストプラクティスに従って Copilot の実装を案内したことを確認します。アクセシビリティ上の問題や改善点があれば、前の PR と同様に **@copilot** をコメントでメンションして変更を依頼できます。

## 任意の演習 — 委任を続ける

クラウドエージェントには、実際のバックログ作業を割り当て、別の作業に移る方法が適しています。リポジトリにいくつか issue を作り、Copilot に割り当ててみましょう。

- ゲーム詳細ページに支援者向けの関心フォームを作成する
- ゲーム一覧ページにページネーションを実装する
- データアクセスヘルパーに入力検証とエラー処理を追加する

## まとめ

Cloud agent ハーネスを完了しました。指示ファイルを確認し、issue をクラウドエージェントに割り当て、環境準備と非同期作業を観察し、アクセシビリティ用カスタムエージェントを作成・利用し、エージェントページからセッションを監視して指示を加えました。最後にクラウドエージェントの PR をレビューし、**@copilot** をメンションして変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。さらに学ぶ場合は、次のハーネスも体験してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェントモードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan、Autopilot、エージェントスキル、QA エージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルからレビュー済み変更を提供します。

自分のリポジトリでは、リファクタリングやテストカバレッジの issue をクラウドエージェントに割り当てたり、別分野のカスタムエージェントを作成したり、異なる技術スタック向けに `copilot-setup-steps.yml` を設定したりできます。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [クラウドエージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot クラウドエージェントのファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
