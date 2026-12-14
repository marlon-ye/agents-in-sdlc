---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、指示、スキル更新、QA プロファイル、テストをまとめて確認し、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリング機能、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストは同じブランチに保存されています。まとめて確認してプルリクエストを作成しましょう。最初の star-rating PR は自分でマージしましたが、今回は **Agent Merge** にプロセスを管理させます。

> [!NOTE]
> 通常は機能、指示、スキル、QA エージェントを複数の PR に分けます。このワークショップでは、手順を簡潔にするため、フィルタリングと品質ワークフロー全体をひとつの会話とブランチで進めました。

このレッスンでは、Agent Merge の概要、機能全体と検証結果の確認、フィルタリング PR の作成、レビュー後に Agent Merge を有効にして PR がマージされたことの確認を行います。

## シナリオ

フィルタリング機能の作業を通じて、Copilot で計画、実装、検証を行いました。Tailspin Toys は、マージを許可する権限を開発者が保ったまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プルリクエストをマージ可能にするために必要な残りの作業を自動化します。有効にすると、失敗した CI チェックの修正、レビューコメントへの対応、必要な場合の rebase など、PR をブロックしている問題に取り組みます。リポジトリで許可されていれば、最後に GitHub の自動マージを有効にします。

これまでは自分で **Merge pull request** を選択していました。Agent Merge に任せることもできますが、有効化する前に作業をレビューして準備ができていることを確認してください。

## Agent Merge で PR を管理する

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで PR を作成します。
5. `/pr agentmerge` で Agent Merge を有効にします。
6. Copilot が PR の CI を監視します。すべて成功すると、マージが実行されます。
7. Copilot から `PR #14 was squash-merged successfully.` のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージキュー、リポジトリ設定、権限を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可される場合はレビュー済みの手動マージを行います。

## まとめと次のステップ

コード生成、テストと検証、プルリクエストの処理を自動化しました。次は[Copilot CLI の便利なスラッシュコマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
