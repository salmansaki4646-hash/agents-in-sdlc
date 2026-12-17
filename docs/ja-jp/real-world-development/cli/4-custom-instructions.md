---
title: "レッスン 4 - カスタム instructions で Copilot を導く"
description: "リポジトリ instructions を確認し、ドキュメント標準を追加してフィルタリング コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使った作業では、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスを Copilot が利用できるようにします。[instruction files][instruction-files] は、必要なコードだけでなく、コードをどのように構造化するかも記述します。フィルタリングを構築したところで、Copilot が使用した instructions を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリ instructions とパススコープの instruction files が agent に届く仕組みを確認する。
- コーディング標準が守られるよう instructions ファイルを更新する。
- instruction files がコードに与える影響を確認する。

## シナリオ

優れた開発チームと同様に、Tailspin Toys には開発プラクティスのガイドラインと要件があります。具体的には次のとおりです。

- コメントはコードを言い換えるのではなく、意図と明確でない判断理由を説明する。
- `db/` と `src/lib/` のエクスポートされた関数は、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化し、該当する場合は注入可能な `db` 引数も含める。
- 再利用可能な Astro component は `Props` contract を文書化し、関連するコードの変更時にはコメントを最新の状態に保つ。
- 既存の書式設定と lint ガイダンスを維持する。

instruction files を使用することで、強調したプラクティスに沿ったタスクを実行するために必要な情報を Copilot が確実に受け取れるようになります。

## Instruction files

カスタム instructions を使うと、コンテキストや設定を Copilot に渡せるため、コーディング スタイルや要件をより正確に理解させられます。この強力な機能により、より関連性の高い提案やコード スニペットを取得できます。好みのコーディング規約、ライブラリ、含めたいコメントの種類などを指定できます。リポジトリ全体または特定のファイル種別向けに、タスク レベルのコンテキストを含む instructions を作成できます。

instruction files は 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction ファイルです。このファイルには、ほとんどのリクエストに関連するプロジェクト レベルの情報を含めます。
- `.github/instructions/*.instructions.md` ファイルは、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の instruction形式やサポート状況は環境によって異なります。特定の形式に依存する前に、[custom instructions のサポート リファレンス][custom-instructions-support] を確認してください。

## プロジェクトのカスタム instruction files を確認する

手始めに、スターター プロジェクトには instruction files が含まれています。変更による影響を確認する前に、既存の内容を確認します。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではありません）で `.github/copilot-instructions.md` を開きます。
3. ファイルを確認し、プロジェクトの簡潔な説明とコーディング ガイダンスに注目します。これらの instructions は、このリポジトリで Copilot とやり取りするすべてのリクエストに適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなど向けの instructions があることに注目してください。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目してください。これは instructions を適用するファイルを決定する glob パターンです。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction files と既存のプロジェクト ファイルへのリンクに注目します。これにより、大規模な instruction セットを再利用しやすい小さな単位に分割し、Copilot が従うべき例を示せます。

## チーム ガイダンスに合わせて instruction files を更新する

既存のファイルは有用な出発点ですが、まだ不足があります。コアの `copilot-instructions.md` ファイルを変更し、新しく生成する TypeScript に TSDoc コメントを追加します。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** という見出しを探します。35 行目付近にあります。
2. 次の内容を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新されたガイダンスを使用する

Copilot CLI は会話の開始時にリポジトリ instructions を読み込みます。更新した instructions を保存した後、フィルタリングの会話を終了して再開し、機能コンテキストを失わずに新しいガイダンスを反映させます。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. リポジトリのルートから `game-filters-cli` ブランチで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示された場合は、フィルタリングの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新されたガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントに注目し、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction files からコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリ instructions とパススコープの instruction files が agent に届く仕組みを確認した。
- コーディング標準が守られるよう instructions ファイルを更新した。
- instruction files がコードに与える影響を確認した。

次は、lint とテストを一貫して実行できるように、再利用可能な `quality-checks` skill を[カスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLI 用 custom instructions を追加する][instruction-files]
- [Custom instructions のサポート][custom-instructions-support]
- [Custom instructions 作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction files のコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
