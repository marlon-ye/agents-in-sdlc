---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズしてフィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。これまで、コードを手動で検証し、指示ファイルでコーディング標準に従うよう Copilot を案内しました。では、テストや lint、継続的インテグレーション (CI) の他の作業はどうでしょうか。

こうしたタスクには、**エージェントスキル**が適しています。スキルを使うと、テストなどの処理を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` スキルを確認します。
- 実行結果のレポート形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys では、ユニットテスト、lint、型チェックに `quality-checks` スキルを使っています。チームは、結果を読みやすくするためにレポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、エージェントが必要に応じて読み込む、再利用可能なタスク指示、実行可能なスクリプト、補助リソースをまとめたものです。基本的には、スキル名のフォルダーと、その中にある `SKILL.md` で構成されます。Markdown ファイルには、スキル名と説明を含むフロントマター、スキルの概要、呼び出すべき状況についてのガイダンスを記載します。必要に応じて、スキルが使うスクリプトなどのリソースをサブフォルダーに含められます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルには、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけが含まれています。

スキルは、チームで共有して再利用できるリポジトリの `.github/skills` フォルダーか、ユーザーの `~/.copilot/skills` フォルダーに配置できます。

## スキルを確認する

Tailspin Toys のチームがユニットテスト、lint、型チェックを実行するために作成した `quality-checks` スキルを確認します。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。説明によって、Copilot がスキルを呼び出す状況を判断します。
3. 指示を読み、テストと lint の処理をどのように案内しているか確認します。
4. スキルに **結果の出力形式**セクションがまだないことを確認します。

## 変更を加える前にスキルを実行する

Copilot CLI から直接、または自然言語でスキルを呼び出せます。まず、3 つのチェックを実行するよう Copilot に依頼します。

1. Interactive モードでフィルタリングの会話に戻ります。
2. 次のプロンプトを送信します。

   ```plaintext
   ユニットテスト、lint、型チェックのために quality-checks スキルを実行してください。
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

何を実行したか、成功したか、ツールがどのような結果を報告したかがわかる、より良いレポートにしましょう。スキルを更新してその形式で結果を出力させます。

1. `.github/skills/quality-checks/SKILL.md` を開きます。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## 結果の出力形式

   完了したら、実行した各コマンドと、成功、失敗、ブロックのいずれだったかを報告します。テスト件数、実行時間、エラー、警告、その他の指標は、ツールが報告した場合に限り記載します。失敗やブロックがある場合は次の対応を明示し、スキップまたは未完了のチェックを成功として報告してはいけません。
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

スキルを更新できました。Copilot CLI は会話を再起動せずに、編集されたスキルを再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 前とまったく同じプロンプトを送信します。

   ```plaintext
   ユニットテスト、lint、型チェックのために quality-checks スキルを実行してください。
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

エージェントスキルをカスタマイズして、既存のスキルを使いました。`quality-checks` スキルを確認し、レポート形式をカスタマイズして、再読み込み後に実行しました。

この変更はフィルタリングの機能 PR に含めます。次は [Playwright MCP サーバー][next-lesson]を使い、Copilot がサイトを直接操作できるようにします。

## スキルのその他の例

コミュニティが公開している次の例は参考資料です。追加の作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図の作成とエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
