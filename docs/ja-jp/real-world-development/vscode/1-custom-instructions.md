---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使う際、コンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に背景情報を伝えたい場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]は、コード生成のガイダンスを提供する主な方法のひとつです。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスで対象を指定した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる仕組みを確認します。
- 現在の指示を使って、フィルタリングに必要なデータ層の最初の処理 (publisher helper) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うことを確認します。
- 次の演習で Copilot が最新のガイダンスを使えるよう、指示の変更とフィルタリング処理を `main` にコミットします。

> [!CAUTION]
> 生成コードは、設定した標準の一部に従わない場合があります。Copilot の動作は確率的です。この演習では、出力の文字列を完全に一致させるのではなく、指示の更新後に動作がどう変化するかを確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プロセスに関するガイドラインと要件があります。データ層にはユニットテストを用意する、UI はダークモードで現代的な見た目にする、コードのドキュメントとして TSDoc の doc コメントを追加する、各ファイルの先頭に役割を説明するコメントブロックを置く、といった内容です。指示ファイルを使い、これらの慣行に沿ってタスクを進めるために必要な情報を Copilot に提供します。

### カスタム指示

カスタム指示でコンテキストや好みを伝えると、Copilot はコーディングスタイルや要件を理解しやすくなります。優先するコーディング規約やライブラリ、コードに含めるコメントなどを指定できます。リポジトリ全体、または特定のファイル種別やタスク向けに指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一ファイルです。技術スタック、開発対象の概要、ベストプラクティスなど、プロジェクト全体に関する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別を対象にできます。たとえば TypeScript、Astro、UI コンポーネントの作成、ユニットテストに関するガイダンスを指定します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、リポジトリレベルの指示と、`applyTo` フロントマターで対象を指定した `*.instructions.md` ファイルの両方をコード生成に使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、他の標準に基づく指示ファイルもサポートしています。[対応する指示ファイル][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

サンプルプロジェクトでは、指示ファイルの代表的な構成を確認できます。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、開発対象の説明、プロジェクト構成、全体的なコーディング標準などを記載します。
- `*.instructions.md` には、ユニットテスト、Astro コンポーネント、データ層などのファイル種別や特定のタスク向けの指示を記載します。
- 自然な言葉で、明確なガイダンスとコードの例を示します。

指示ファイルの作成方法はひとつではありません。実際に試し、プロジェクトに合った方法を見つけましょう。

> [!TIP]
> GitHub Copilot を利用するプロジェクトには、十分な指示ファイルを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを生成してもらうこともできます。VS Code では **チャットの構成 → エージェント指示を生成**、Copilot CLI では `/init` を使います。詳細は各環境のレッスンで説明します。
>
> テンプレートや出発点には、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] も利用できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、コアとなる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で確認してください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明、**エージェントに関するメモ**、**コード標準**、**スクリプト**、**リポジトリ構成**などのセクションを確認します。**コード標準**の中にある **GitHub Actions ワークフロー**のガイダンスも確認してください。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどに関する指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが glob を指定し、ここでは `**/*.test.ts` に一致する TypeScript テストファイルなどを対象にします。
5. このプロジェクトのユニットテスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾まで確認します。他の指示ファイルやプロジェクト内ファイルへのリンクがあり、大きな指示を小さく再利用可能なファイルに分割する方法がわかります。パスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `.github/copilot-instructions.md` の **コードフォーマット要件**にはコーディング標準が記載されていますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc の doc コメントとファイルコメントヘッダーのルールを追加します。

## 変更用のブランチを作成する

変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

最初に現在の指示を使ってプロンプトを送信し、カスタム指示の効果を確認します。後で指示を更新し、同じプロンプトを再送信して違いを見ます。

1. 前の演習で開いたエディタータブを閉じ、Copilot が必要なコンテキストだけを使うようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置先を示します。
3. Chat ビューのエージェント一覧から **Agent** を選択し、ファイルを編集できるようにします。

   ![Chat ビューのエージェント選択メニューを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べ、ヘルパーファイルやテストを更新します。
6. `db` クライアントを最初の引数に取り、publisher の型付き配列を返す関数が提案されます。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ層規約によるものです。
7. 提案されたコードに TSDoc の doc コメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc コメントを追加する場合があります。その場合でも問題ありません。指示を更新した後の一貫性の向上を確認することが目的です。

## リポジトリ標準を追加する

`.github/copilot-instructions.md` は、Copilot にプロジェクト全体の情報を提供します。コード提案を改善するために、リポジトリのコーディング標準を明記しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **コードフォーマット要件**を探します。コード内ドキュメントのルールがまだないことを確認します。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリレベルの `.github/copilot-instructions.md` は全体的なガイダンスに、`*.instructions.md` は特定の言語やファイル種別、タスクに使います。今回追加した doc コメントのルールのようなプロジェクト全体の標準には、リポジトリレベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をリセットします。
2. `src/lib/publishers.ts` を選択します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準を Copilot に適用し、次の演習で使う実際のコードに反映できました。

## 指示をコミットしてブランチをプッシュする

指示ファイルも、他のリポジトリアセットと同じようにソース管理します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 次のコマンドを実行し、指示とヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. 指示の変更と Copilot が行ったヘルパーの変更をステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の issue に関連付けたプルリクエストを作成します。接続済みの GitHub ツールを使うよう Copilot に依頼できます。

> [!NOTE]
> この演習では初めて Copilot に GitHub 上の操作を依頼します。テンプレートプロジェクトでは GitHub ツールがワークスペースに設定済みです。初回の利用時に VS Code から GitHub へのサインインを求められた場合は、案内に従って認証します。この接続の仕組み (Model Context Protocol) は後の演習で説明します。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント一覧で **Agent** が選択されていることを確認します。
3. 指示ファイルを更新する issue を探し、現在のブランチから PR を作成して、指示の更新と publisher helper の追加を説明するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。GitHub 操作の許可を求められたら、コマンドを確認して必要に応じて **Allow** を選択します。
5. PR が作成されたら、次のプロンプトでマージし、ローカルのブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作とシェルコマンドの許可を求められたら、コマンドを確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトの指示ファイルを Copilot が利用する仕組みを確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の指示でコード生成プロンプトを実行しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、提案されたコードが新しい標準を採用することを確認しました。
- 次の演習で使えるよう、指示の変更とヘルパーを `main` にコミットしました。

次は [エージェントモード][next-lesson]で、コードベース全体に新機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けの優れたカスタム指示を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
