---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキストの管理、モデルの選択、セッションの共有、クラウドへの委任に使うコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI には、多くのスラッシュコマンドがあります。これらを使うと、高度な機能、内部情報、追加の構成オプションを利用できます。これまで `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。ここでは、さらに便利なコマンドを確認します。

このレッスンでは、`/context` と `/compact` で会話コンテキストを調べ、`/model` で利用可能なモデルを確認し、`/share` でセッションをエクスポートまたは共有し、並列作業、worktree、クラウドエージェントへの委任のオプションを学びます。

## シナリオ

CLI の主なワークフローを終えました。ここでは、コンテキスト管理、モデルの切り替え、セッション共有、[Copilot クラウドエージェント][about-cloud-agent]への委任などを確認します。

## Copilot CLI のコンテキストを確認する

大きなタスクでは、モデルの最大コンテキストウィンドウに達することがあります。Copilot CLI は必要に応じて会話を自動的に圧縮します。スラッシュコマンドを使って状態を確認し、自分で圧縮することもできます。

1. Codespace に戻り、まだ起動していない場合はリポジトリのルートから Copilot CLI を起動します。
2. `/context` を入力し、モデル、現在のトークン使用量、システム指示・ツール・メッセージ・空き容量の内訳を確認します。
3. `/compact` を入力して会話を圧縮します。
4. 再度 `/context` を実行して比較します。会話が短い場合、大きな違いがないこともあります。

> [!NOTE]
> コンテキストウィンドウが埋まると、Copilot CLI は自動的に圧縮します。タイミングを選びたい場合は `/compact` を使います。無関係なタスクを始めるときに新しい会話にしたい場合は `/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者によって好みも異なります。Copilot CLI では利用可能なモデルを一覧表示し、選択できます。

1. `/model` を入力します。
2. 利用可能なモデルと使用量に関する情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選ぶか、<kbd>Esc</kbd> で一覧を閉じます。

## セッションを共有する

チームで学びを共有すると、AI ツールの活用を改善できます。`/share` を使うと、セッションを Markdown または HTML にエクスポートしたり、共有可能なリンクや GitHub gist を作成したりできます。

1. `/help` を入力し、インストール済みバージョンの `/share` オプションを確認します。
2. 共有する場合は、目的に合った出力先を選択します。たとえば `/share file` はローカルの Markdown ファイルを作成します。
3. 送信または公開する前に、エクスポート内容を確認します。プロンプト、応答、プロジェクト情報が含まれることがあります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容を公開しないでください。

## 任意: 作業の拡張や委任

ワークショップの主要な内容は完了しました。Copilot CLI には、大きなタスクに便利なコマンドもあります。

- `/fleet` は独立したサブタスクをサブエージェントに割り当て、並行実行できます。
- `/worktree` は別のタスク用に分離された Git worktree を作成できます。
- `/delegate` はタスクを Copilot クラウドエージェントに送り、非同期に作業してプルリクエストを作成できます。

これらのコマンドは追加の worktree やリモート作業を作る可能性があるため、任意の手順です。試すときは、範囲を明確にした新しいタスクから始め、通常の手順で結果をレビューしてください。非同期エージェントをさらに学ぶ場合は、[クラウドエージェントのワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

スラッシュコマンドを使って Copilot CLI を構成し、セッションを共有し、内部の状況を確認しました。次は[学んだことを振り返り][next-lesson]、今後の学習につなげます。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot クラウドエージェントについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
