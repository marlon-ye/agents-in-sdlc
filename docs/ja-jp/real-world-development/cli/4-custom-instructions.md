---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う際、コンテキストが重要です。タスクを特定の方法で実行したい場合は、Copilot がガイダンスを参照できるようにします。[指示ファイル][instruction-files]は、どのコードを生成するかだけでなく、どのように構成するかも伝えます。ここでは、Copilot が使った指示を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。

このレッスンでは、リポジトリの指示とパスで対象を指定した指示ファイルがエージェントに伝わる仕組みを確認し、コーディング標準に従うよう指示ファイルを更新して、コードへの影響を確認します。

## シナリオ

Tailspin Toys の開発ガイドラインには、意図や自明でない判断を説明するコメント、`db/` と `src/lib/` のエクスポート関数の TSDoc/JSDoc、Astro コンポーネントの `Props` 契約のドキュメント化、既存のフォーマットと lint 指針の維持が含まれます。指示ファイルを使って、Copilot に必要なコンテキストを与えます。

## 指示ファイル

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝え、関連性の高いコードを生成できます。指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへの**すべての**リクエストで Copilot に送られる、プロジェクト全体の指示です。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクを対象とする指示です。

> [!NOTE]
> 他の指示形式やサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム指示サポートのリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには指示ファイルが含まれています。変更前に内容を確認します。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの説明とコーディングガイダンスを確認します。この指示はリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` を開き、Astro、Drizzle データ層、テストなどの指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、適用範囲を決める `applyTo` フィールドを確認します。
6. `.github/instructions/drizzle.instructions.md` のリンクから、再利用可能な指示ファイルや参考ファイルを参照する方法を確認します。

## チームのガイダンスに合わせて指示を更新する

新しい TypeScript コードに TSDoc コメントを追加するため、`copilot-instructions.md` を更新します。

1. **Code formatting guidance** セクション (35 行目付近) を探します。
2. 最後の項目として次の Markdown を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話開始時にリポジトリの指示を読み込みます。更新した指示を反映しつつ機能のコンテキストを保つため、会話を終了して再開します。

1. フィルタリングの会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動保存します。
2. リポジトリのルートで `game-filters-cli` ブランチに切り替え、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められたらフィルタリングの会話を選び、`game-filters-cli` ブランチにいることを確認します。

3. 次のように依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。次は[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
