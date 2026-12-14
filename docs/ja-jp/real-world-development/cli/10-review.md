---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連の開発ワークフローを体験しました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、用意されたフィルタリング issue を見つけました。
- star rating を追加し、ポート転送したブラウザーで確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリング issue から始め、Plan モードで方法を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントを案内し、既存の `quality-checks` スキルを更新して、ユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- QA カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーで得た証拠を確認しました。
- フィルタリングの変更全体をレビューし、Agent Merge による PR の処理を承認しました。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認しました。

## 公開した変更

このワークショップには、更新済み `main` から作成する別々のブランチに、2 つの PR があります。

1. **Star ratings**: ゲームカードに既存の `starRating` と未評価状態を表示します。
2. **Filtering and quality workflow**: フィルタリングを実装し、指示を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連テストを追加します。

ワークショップを簡潔にするため、フィルタリングの計画から PR 作成までを同じ会話とブランチで行いました。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP 経由で Copilot が行うブラウザー確認を実施しました。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、新しい形式で報告します。QA はこれらの結果に要件とテスト範囲のレビューを加えました。

追加のテストは実際の不足を補うべきです。新たなテストが不要と判断される QA 結果も適切な場合があります。マージを許可する前にコードと証拠をレビューし、変更後は関連する証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが作業の質に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。指示は標準を示し、スキルは繰り返し使う作業をまとめ、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。実装前の検討には **Plan**、焦点を絞った変更には **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業にはより高性能なモデルを選べます。

インフラと同様にコンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えると、出力が大きく変わります。

## さらに試す

- `/review` でコードレビューエージェントに変更を分析させる
- `/rubber-duck` で問題を説明し、別の視点を得る
- `/fleet` で独立したサブタスクを並行して調整する
- `/worktree` で別のタスクを分離する
- `/delegate` で Copilot クラウドエージェントに作業を委任する

## 次のステップ

ツールの習熟には、継続して使うことが大切です。本番コード、趣味のコード、作りたいと思いながら手を付けていなかった小さなアプリなどで活用しましょう。チームで学びを共有し、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。他の環境も体験するには、[VS Code ワークショップ][vscode]、[GitHub Copilot アプリのワークショップ][app]、[Copilot クラウドエージェントのワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
