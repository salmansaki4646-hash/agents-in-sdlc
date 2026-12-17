---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI と作業する場合、コンテキストが鍵となります。タスクを特定の方法で行う必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストに確実にアクセスできるようにする必要があります。特定のコンテキストを共有する方法はいくつかあります。中でも重要なのが、コード生成に関するガイダンスを提供する[命令ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパススコープの命令ファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に届く仕組みを確認する。
- 現在の命令を使用してフィルタリング用の最初のデータスライス (パブリッシャーヘルパー) を生成する。
- 新しいリポジトリ全体の標準を `.github/copilot-instructions.md` に追加する。
- 同じプロンプトを再実行し、生成されたコードが新しい標準を採用する様子を確認する。
- 命令の更新とフィルタリングスライスを `main` にコミットし、次の演習で更新されたガイダンスを Copilot が使用できるようにする。

> [!CAUTION]
> 生成されたコードは、設定した標準の一部に一致しない場合があります。Copilot は非決定的です。この演習の目的は、命令を更新した後の動作の傾向の変化を確認することであり、出力を文字単位で一致させることではありません。

## 命令ファイル

### シナリオ

優れた開発チームと同様に、Tailspin Toys には開発方法に関するガイドラインと要件があります。主な内容は次のとおりです。

- データ層には常に単体テストが必要です。
- UI はダークモードでモダンな印象にする必要があります。
- コードには TSDoc ドキュメントコメントとしてドキュメントを追加する必要があります。
- 各ファイルの先頭には、そのファイルの目的を説明するコメントブロックを追加する必要があります。

命令ファイルを使用することで、強調された方法に沿ってタスクを実行できる適切な情報を Copilot に確実に提供します。

### カスタム命令

カスタム命令を使用すると、コーディングスタイルや要件を Copilot に理解させるためのコンテキストと設定を提供できます。推奨するコーディング規約、ライブラリ、コード内で使用するコメントの種類などを指定できます。リポジトリ全体または特定のファイル種類に対して命令を作成し、タスクレベルのコンテキストを提供できます。

命令ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリの**すべて**のリクエストで Copilot に送信される単一の命令ファイルです。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種類に対応するために作成できます。

> [!NOTE]
> IDE で作業する場合、命令ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、コード生成時にリポジトリレベルの命令と `applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使用します。
>
> また、Copilot は AGENTS.md や CLAUDE.md ファイルなど、ほかの標準を使用する[命令ファイル][custom-instructions-support]にも対応しています。

### 命令ファイル管理のベストプラクティス

命令ファイルの作成を詳しく説明するのはワークショップの範囲外です。サンプル プロジェクトの例は、概要レベルでは次の代表的なアプローチを示しています。

- `copilot-instructions.md` の命令は、構築中の内容の説明、プロジェクト構造、グローバルなコーディング標準など、プロジェクトレベルのガイダンスに絞ります。
- `*.instructions.md` ファイルには、単体テスト、Astro コンポーネント、データ層などのファイル種類や特定のタスク向けの固有の命令を記載します。
- 自然言語を使用し、望ましいコードと望ましくないコードの例を示して明確にガイドします。

命令ファイルの作成方法も、AI の使用方法と同様に一つではありません。実験を通してプロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するプロジェクトには、充実した命令ファイルを用意することをお勧めします。[UI 更新][ui-instructions]や [Astro][astro-instructions]など、多数のタスク用ファイルがあります。
>
> Copilot は命令ファイルの生成も支援できます。たとえば、VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など、利用するサーフェスごとに操作方法が異なります。
>
> 開始点を探す場合は、命令ファイル、カスタムエージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム命令ファイルを確認する

リポジトリに付属する命令ファイルを確認します。エディターまたは GitHub Web UIで開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の入れ子になった **GitHub Actions Workflows** ガイダンスにも注目してください。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどの命令があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリルートからの相対 glob を使って適用対象を決定します。ここでは `**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. このプロジェクトで単体テストを作成するための固有の命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。ほかの命令ファイルや既存ファイルへのリンクがあることを確認してください。パスは命令ファイルからの相対パスです。

> [!NOTE]
> **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内ドキュメントのルールはまだありません。次の手順で TSDoc ドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従って、変更用ブランチを作成します。

1. 前の演習の Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する**前**に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を開始する前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。

現在の命令ファイルを使用してプロンプトを送信し、カスタム命令の影響を確認します。後で命令を更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いていたエディター タブを閉じ、Copilot に必要なコンテキストだけを渡します。
2. `src/lib/publishers.ts` を開き、ヘルパーを配置する場所を Copilot に示します。
3. Chat ビューのエージェントドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査し、ヘルパーファイルとテストにまたがるコード更新を適用します。
6. 提案されたヘルパーは、最初の引数として `db` クライアントを受け取り、パブリッシャーの型付き配列を返す型付き関数です。これは `.github/instructions/drizzle.instructions.md` (`src/lib/*.ts` に適用) のデータ層規約によるものです。
7. 提案されたコードには、TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーがありません。

> [!CAUTION]
> Copilot は確率的なため、指示がなくてもドキュメントコメントを追加する場合があります。その場合でも問題ありません。重要なのは、命令を更新した後に一貫性が向上する傾向を確認することです。

## 新しいリポジトリ標準を追加する

前述のとおり、`.github/copilot-instructions.md` はプロジェクトレベルの情報を Copilot に提供します。リポジトリのコーディング標準を記載して、コード提案を改善しましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近の **Code formatting requirements** セクションを探します。標準が記載されていますが、コード内ドキュメントのルールがないため、生成されたヘルパーにドキュメントコメントがありませんでした。
3. 既存の標準の直下に次の Markdown を追加し、ファイルコメントヘッダーと TSDoc ドキュメントコメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリレベルの `.github/copilot-instructions.md` はグローバルガイダンス、特定の言語やファイル種類向けの `*.instructions.md` ファイルなどで構成できます。リポジトリレベルのファイルは、追加したドキュメントコメントルールなどのプロジェクト全体の標準に適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してバッファーをクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot に正しいファイルを対象させます。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルは、次のようなコメントブロックで始まります。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数には、次のような TSDoc コメントが含まれます。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準を Copilot に反映させ、次の演習で使用する実際のコードに適用できました。

## 命令とヘルパーをコミットしてブランチをプッシュする

命令ファイルはリポジトリのほかの資産と同様に、ソース管理を使って管理します。ブランチをコミットしてプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナル ウィンドウを開きます。
2. ターミナルで、命令の更新とヘルパーの変更があることを確認するために次を実行します。

   ```bash
   git status
   ```

3. 命令の更新とヘルパー基盤用に Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたため、バックログのドキュメント標準 Issue と関連付けるプルリクエストを作成します。Copilot はプロジェクトに接続された GitHub ツールを使用してこの作業を代行できます。Copilot に Issue の検索、新しい PR の作成、PR のマージを依頼します。

> [!NOTE]
> これは Copilot が GitHub 上で操作を行う最初の演習です。プロジェクトテンプレートでは GitHub のツールがワークスペースに接続されているため設定は不要です。Copilot が初めてツールを使用すると、VS Code から GitHub へのサインインを求められる場合があります。指示に従って許可してください。ツールの接続方法は、後の演習で確認します。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントピッカーで **Agent** を選択します。
3. 命令ファイルの更新に関連する Issue を検索し、現在のブランチから、命令の更新と新しいパブリッシャーヘルパー基盤の両方を説明する PR を作成するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot は Issue の検索と PR の作成を開始します。
5. Copilot が GitHub 上の操作を実行するときに **Allow** と表示されたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使って PR をマージし、ローカルブランチを main に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェルコマンドの実行を許可するプロンプトが表示されたら、確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援により、プルリクエストの作成とマージが完了しました。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat を使用して次を行いました。

- 既存の命令でコード生成プロンプトを送信し、Copilot の生成結果を確認する。
- 新しいリポジトリ全体の標準を `.github/copilot-instructions.md` に追加する。
- 同じプロンプトを再実行し、提案されたコードが新しい標準を採用する様子を確認する。
- 命令の更新とヘルパー基盤を `main` にコミットし、次の演習で使用できるようにする。

次は、Copilot がコードベース全体に新機能を追加する際に、これらの命令を[エージェントモード][next-lesson]で使用します。

## リソース

- [GitHub Copilot カスタマイズ用の命令ファイル][instruction-files]
- [カスタム命令作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot - 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
