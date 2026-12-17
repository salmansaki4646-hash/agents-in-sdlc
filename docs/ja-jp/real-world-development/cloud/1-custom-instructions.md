---
title: "演習 1 - カスタム命令 (クラウドエージェント)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot クラウドエージェント →][next-lesson]

生成 AI と作業する場合、コンテキストが鍵となります。タスクを特定の方法で行う必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストに確実にアクセスできるようにする必要があります。[命令ファイル][instruction-files]を使うと、このガイダンスを提供でき、Copilot は「何をするか」だけでなく「どのようにするか」を理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパススコープの命令ファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に届く仕組みを確認する。
- 新しいリポジトリ全体の標準を `.github/copilot-instructions.md` に追加する。

> [!NOTE]
> VS Code ハーネスや CLI ハーネスとは異なり、この演習ではプロンプトのビフォー/アフターを行いません。Copilot クラウドエージェントは GitHub Issue で非同期に作業するため、リアルタイムで影響を並べて示すのは難しいためです。クラウドエージェントが作成したプルリクエストをレビューするときに、このハーネスの後半で命令ファイルの影響を確認できます。

## 命令ファイル

### シナリオ

優れた開発チームと同様に、Tailspin Toys には開発方法に関するガイドラインと要件があります。主な内容は次のとおりです。

- データ層には常に単体テストが必要です。
- UI はダークモードでモダンな印象にする必要があります。
- コードには TSDoc ドキュメントコメントとしてドキュメントを追加する必要があります。
- 各ファイルの先頭には、そのファイルの目的を説明するコメントブロックを追加する必要があります。

命令ファイルを使用することで、強調された方法に沿ってタスクを実行できる適切な情報を Copilot に確実に提供します。

### カスタム命令

カスタム命令を使用すると、コーディングスタイルや要件を Copilot に理解させるためのコンテキストと設定を提供できます。この強力な機能は、より関連性の高い提案やコード スニペットを得るための方向付けに役立ちます。推奨するコーディング規約、ライブラリ、コード内で使用するコメントの種類などを指定できます。リポジトリ全体または特定のファイル種類に対して命令を作成し、タスクレベルのコンテキストを提供できます。

命令ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリの**すべて**のリクエストで Copilot に送信される単一の命令ファイルです。このファイルには、構築中の内容の概要、使用している技術スタック、ベストプラクティス、その他のグローバルガイダンスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクまたはファイル種類に対応するために作成できます。たとえば、TypeScript や Astro のガイドライン、UI コンポーネントの作成、単体テストの新規作成などに使用できます。

> [!NOTE]
> IDE で作業する場合、命令ファイルはコード補完や次の編集候補ではなく、Copilot Chat のコード生成にのみ使用されます。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、コード生成時にリポジトリレベルの命令と `applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使用します。
>
> また、Copilot は [AGENTS.md や CLAUDE.md ファイルなど、ほかの標準を使用する命令ファイル][custom-instructions-support]にも対応しています。

### 命令ファイル管理のベストプラクティス

命令ファイルの作成について詳しく説明するのはワークショップの範囲外です。ただし、サンプル プロジェクトの例は代表的なアプローチを示しています。概要は次のとおりです。

- `copilot-instructions.md` の命令は、構築中の内容の説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクトレベルのガイダンスに絞ります。
- `*.instructions.md` ファイルには、ファイル種類 (単体テスト、Astro コンポーネント、データ層) または特定のタスクに固有の命令を記載します。
- 自然言語を使用します。ガイダンスを明確にし、コードの望ましい例と望ましくない例を示します。

AI の使用方法に決まった方法がないのと同様に、命令ファイルの作成方法も一つではありません。実験を通して、プロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには、充実した命令ファイルを用意する必要があります。このプロジェクトでは、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、多数のタスクに対応するファイルがあることがわかります。
>
> Copilot は命令ファイルの生成も支援できます。提供される操作方法は Copilot の利用方法ごとに異なります (VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など)。該当するレッスンで関連する操作方法を確認できます。
>
> テンプレートや開始点が必要ですか。[awesome-copilot][awesome-copilot]では、命令ファイル、カスタムエージェント、その他のリソースを確認できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム命令ファイルを確認する

リポジトリに付属する命令ファイルを確認します。`copilot-instructions.md` が 1 ファイルあり、さまざまなタスク用の `*.instructions.md` ファイルも用意されています。エディターまたは GitHub Web UIで開いて確認してください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の入れ子になった **GitHub Actions Workflows** ガイダンスにも注目してください。これは Copilotとのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどの命令があることを確認してください。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートからの相対 glob を使って適用対象を決定します。この例では、`**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. このプロジェクトで単体テストを作成するための固有の命令を確認します。
6. 最後に、`.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` やプロジェクト内の既存ファイルへのリンクがあることを確認してください。これにより、大規模な命令セットを再利用可能な小さなファイルに分割し、Copilot が従う例を指定できます (ここではパスはリポジトリルートではなく、命令ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントに関するルールはまだありません。次の手順で、TSDoc ドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

次の手順では、ドキュメントを TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーとしてコード内に配置するルールを追加します。この演習で 1 回だけ行う編集です。Copilot クラウドエージェントは、後で割り当てる Issue の作業時にこのルールを取得します。

編集前に、作業ブランチを作成します (クラウドエージェントは Issue が対象とするブランチから命令を読み取りますが、編集はクリーンにコミットします)。

1. Codespace のターミナルから、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` はプロジェクトレベルの情報を Copilot に提供するためのものです。リポジトリのコーディング標準を記載し、コード提案の質を高めましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準を記載していますが、コード内ドキュメントのルールがないため、生成されたヘルパーにドキュメントコメントが含まれていませんでした。
3. 既存の標準の直下に、次の Markdown を追加し、ファイルコメントヘッダーと TSDoc ドキュメントコメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンでも確認したとおり、リポジトリレベルの `.github/copilot-instructions.md` にはグローバルガイダンスを、特定の言語やファイル種類またはタスク向けには `*.instructions.md` ファイルを作成できます。リポジトリレベルのファイルが、追加したドキュメントコメントルールなどのプロジェクト全体の標準に適した場所です。

## 命令の更新をコミット、プッシュ、マージする

クラウドエージェントは Issue が対象とするブランチの命令ファイルを読み取ります。次の演習で Issue を Copilot に割り当てるとき、Copilot は `main` からブランチを作成します。そのため、命令の変更は `main` に反映させる必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成してマージします。クラウドエージェントは次の演習で Issue を割り当てたときに、この命令を読み取ります。

> [!TIP]
> ワークショップのために `main` で直接作業する場合は、ブランチを作成せずに `main` へ直接コミットできます。ブランチ作成手順は、実際のプロジェクトで行う一般的な作業にワークショップを合わせるためのものです。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する仕組みを確認し、新しいリポジトリ全体の標準を `.github/copilot-instructions.md` に追加しました。このハーネスの残りの演習で作成されるクラウドエージェントのプルリクエストで、この標準が実際に使用されることを確認します。

次は、[最初の Issue を Copilot クラウドエージェントに割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用の命令ファイル][instruction-files]
- [カスタム命令作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
