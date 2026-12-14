---
title: "演習 1 - カスタム指示 (クラウドエージェント)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot クラウドエージェント →][next-lesson]

生成 AI を使う際、コンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に背景情報を知らせたい場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot は何をするかだけでなく、どのように実行するかも理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスで対象を指定した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code および CLI のハーネスとは異なり、この演習では変更前後のプロンプトを実行しません。Copilot クラウドエージェントは GitHub issue を使って非同期に動作するため、リアルタイムで並べて効果を示すのが難しいためです。このハーネスの後半で、クラウドエージェントが作成したプルリクエストをレビューするときに、指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

適切な開発チームとして、Tailspin Toys には開発プロセスに関するガイドラインと要件があります。たとえば、次のようなものです。

- データ層には必ずユニットテストを用意します。
- UI はダークモードで、現代的な見た目にします。
- コードのドキュメントとして TSDoc の doc コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使うことで、これらの開発慣行に沿ってタスクを実行するために必要な情報を Copilot に与えます。

### カスタム指示

カスタム指示を使うと、コンテキストや好みを Copilot に伝え、コーディングスタイルや要件を理解しやすくできます。優先するコーディング規約やライブラリ、コードに含めたいコメントの種類などを指定できます。リポジトリ全体、または特定のファイル種別やタスクに対する指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。Copilot に送るチャットまたは CLI のリクエストの大半に関係する、プロジェクトレベルの情報を記載します。技術スタック、開発対象の概要、ベストプラクティス、全般的なガイダンスなどが該当します。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種別に対する指示です。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニットテストの追加といったタスクのガイダンスを指定できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントでは、リポジトリレベルの指示ファイルと、`applyTo` フロントマターで対象を指定した `*.instructions.md` ファイルの両方がコード生成に使われます。
>
> また Copilot は、AGENTS.md や CLAUDE.md など、他の標準に基づく指示ファイルもサポートしています。[対応する指示ファイルの一覧][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成に関する詳しい説明はこのワークショップの範囲外ですが、サンプルプロジェクトには代表的な方法を示しています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、開発対象の説明、プロジェクト構成、全体的なコーディング標準など、プロジェクト全体に関する情報を記載します。
- `*.instructions.md` ファイルには、ユニットテスト、Astro コンポーネント、データ層などのファイル種別、または特定のタスク向けの指示を記載します。
- 自然な言葉で、明確なガイダンスと例を示します。コードの良い例と避けるべき例を含めてください。

指示ファイルの作成方法はひとつではありません。AI の使い方と同じように、実際に試しながらプロジェクトに合った方法を見つけましょう。

> [!TIP]
> GitHub Copilot を利用するプロジェクトには、十分な指示ファイルを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを生成してもらうこともできます。各環境で手順は異なります (たとえば VS Code の **チャットの構成 → エージェント指示を生成**、Copilot CLI の `/init`)。詳細は各環境のレッスンで説明します。
>
> テンプレートや出発点を探していますか。[awesome-copilot][awesome-copilot] には、指示ファイル、カスタムエージェント、その他のリソースが集められています。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる指示ファイルを確認します。コアとなる `copilot-instructions.md` が 1 つあり、さまざまなタスク向けの `*.instructions.md` ファイルが複数あります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明や、**エージェントに関するメモ**、**コード標準**、**スクリプト**、**リポジトリ構成**などのセクションを確認します。**コード標準**内の **GitHub Actions ワークフロー**に関する指示も確認してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどに関する指示が含まれています。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象となるファイルを決める glob パターンを指定しています。ここでは、`**/*.test.ts` に一致するファイルなど、すべての TypeScript テストファイルが対象です。
5. このプロジェクトのユニットテスト作成に関する指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾まで確認します。`unit-tests.instructions.md` などの別の指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示セットを小さく再利用可能なファイルに分割し、コード生成時の参考例を Copilot に示す方法がわかります。ここに記載されたパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **コードフォーマット要件**には、プロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc の doc コメントとファイルコメントヘッダーに関するルールを追加します。

## リポジトリ標準を追加する

ここで編集するのは、コード内に TSDoc の doc コメントとファイルレベルのコメントヘッダーを追加するという、プロジェクト全体に適用するルールです。クラウドエージェントは、このハーネスの後半で割り当てる issue に取り組むとき、このルールを参照します。

編集の前に、作業ブランチを作成します (クラウドエージェントは issue が対象とするブランチの指示を読み込みますが、ここでは編集内容をきちんとコミットします)。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` はプロジェクトレベルの情報を Copilot に提供します。リポジトリのコーディング標準として明記し、コード提案を改善しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. **コードフォーマット要件**セクションを探します。27 行目付近にあります。既存のコーディング標準を確認します。生成されたヘルパーに doc コメントがなかったのは、コード内ドキュメントのルールがまだないためです。
3. 既存の標準の直後に、次の Markdown 行を追加し、ファイルコメントヘッダーと TSDoc の doc コメントを Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、リポジトリレベル (`.github/copilot-instructions.md`) に全体的な指示を設定したり、特定の言語、ファイル種別、タスク向けに `*.instructions.md` ファイルを作成したりできます。追加した doc コメントのルールのようなプロジェクト全体の標準には、リポジトリレベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

クラウドエージェントは、issue の対象ブランチにある指示ファイルを読み込みます。次の演習で Copilot に issue を割り当てると、Copilot は `main` からブランチを作成します。指示をクラウドエージェントに使わせるには、変更を `main` に反映してください。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。次の演習で割り当てる issue に取り組むとき、クラウドエージェントはこの指示を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチの作成を省略して、変更を `main` に直接コミットできます。ここでは、実際のプロジェクトでの作業方法を体験できるようにブランチを使っています。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを読み取る仕組みを確認し、リポジトリ全体に適用する標準を `.github/copilot-instructions.md` に追加しました。このハーネスの後半で、クラウドエージェントが作成するプルリクエストにこの標準が反映されます。

次は [Copilot クラウドエージェントに最初の issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けの優れたカスタム指示を書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
