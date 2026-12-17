---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションに対する単純な更新でも、通常は複数のファイルの更新やテスト実行が必要です。開発者は必要なファイルを探し、変更し、テストを実行し、デバッグし、見落としたファイルを特定し、再度更新するという作業を繰り返します。

Copilot エージェントモードは、このような作業を支援します。

Copilot エージェントモードは IDE 内でより自律的に動作し、開発者に近い方法で既存のプロジェクト構造を調査し、必要な更新を実行し、テストなどのタスクを実行し、検出された問題を自動修正します。エージェントモードを使用してサイトに新機能を追加する方法を確認します。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは異なる操作体験向けに作られています。エージェントモードは IDE 内で作業し、迅速なフィードバックと対話を可能にします。クラウドエージェントはチームメンバーのように非同期で作業し、Issue とプルリクエストで対話するペアプログラマーとして設計されています。

この演習では、次の方法を学びます。

- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定して一貫性のある変更を行う仕組み。
- GitHub Copilot エージェントモードが UI とデータ層にまたがる新機能を実装する方法。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする方法。

## シナリオ

ゲーム数が増えているため、ユーザーがカテゴリとパブリッシャーでフィルターできるようにします。前の演習でパブリッシャーヘルパーを追加したため、Copilot エージェントモードを使って残りのデータ層、UI、テスト作業を完了します。

## Tailspin Toys Web サイトを起動する

変更を行う前に、Tailspin Toys Web サイトを確認して現在の機能を理解します。

この Web サイトは、開発者テーマを持つボードゲームクラウドファンディングプラットフォームです。ユーザーがゲームを登録し、詳細を表示できます。単一の Astro アプリであり、ビルド時にページを静的 HTML としてレンダリングします。ページはフロントマター内で Drizzle ORM を介してローカル SQLite データベースに直接クエリを実行します。バックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、対話機能は標準 DOM API を使用する小さなスコープの Astro `<script>` に追加します。

### Web サイトを起動する

Web サイトの起動を簡単にするため、単一の Astro 開発サーバーを開始する `npm run dev` タスクが用意されています。GitHub Codespaceで次の手順を実行します。

1. Codespace に戻ります。前の演習の後に `main` に戻っています。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して Codespace 内に新しいターミナル ウィンドウを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながらターミナルの Astro サーバー アドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace を使用している場合、ターミナルから localhost URL のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace に接続するプライベートトンネルです。

### Web サイトを確認する

Web サイトが起動したら機能を確認できます。主な機能は次のとおりです。

- **Home Page**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの詳細ページを表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を開始する前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。

初期実装は動作していますが、新しい機能を追加して改善します。まずバックログを確認します。テンプレートからプロジェクトをセットアップすると、バックログの Issue が自動作成されています。GitHub Copilot に一覧表示を依頼します。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。**Agent** エージェントは、複数のファイルにまたがる変更を自律的に計画・実装し、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップ作成者は特定のモデルを推奨するものではありません。このワークショップでは Claude Sonnet 4.5 を使用したため、その内容を手順に含めています。一貫したコード提案を得られることを期待していますが、LLM は確率的なため提案がワークショップの内容と異なる場合があります。これは想定される正常な動作です。

> [!NOTE]
> LLM は確率的なため Copilot が異なる MCP コマンドを使用する場合がありますが、タスクは完了できます。

3. 次のプロンプトを Copilot に送信してバックログの Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して Issue を一覧表示するコマンドを実行します。
5. 生成された Issue 一覧を確認します。

Copilot がユーザーにとって最も役立つ項目を基準に優先順位付けしたことがわかります。

## 命令ファイルを確認する

エージェントにコード生成を開始させる前に、Copilot へコンテキストを提供する命令ファイルを確認します。Web サイトに機能を追加する際のガイダンスを含む[ユーザーインターフェイス (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)ファイルを使用します。

1. Codespaceで `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加へのアプローチに関する全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト可能性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle など、ファイル種類ごとの命令ファイルへのリンク。

> [!TIP]
> 命令ファイルでは、ほかの命令ファイルやプロジェクト内のファイルを参照できます。パスは命令ファイルの場所からの相対パスです。これにより複雑な命令を管理しやすい単位に分割し、再利用できます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3つの更新が必要です。

- データ層 (`src/lib/`) の残りのフィルタリングロジックを追加または改善する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページを更新してフィルター UI を追加する。

加えて、マージ前にテストを実行して合格させる必要があります。Copilot エージェントモードがこれらのタスクを実行します。機能を追加しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を選択して UI 命令ファイルを指定します。

   ![UI 命令ファイルの選択例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** を選択したままにします。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** を選択したままにします。
5. バックログの関連 Issue の要件に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot はプロジェクトを調査し、機能に関連するファイルを特定します。データ層ヘルパー、UI、テストを確認します。その後、ファイルを変更し、テストを実行します。

   ![Copilot がプロジェクトファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行います。タスクとコードベースの複雑さによって数分かかる場合があります。作業中にエディターに **Keep** ボタンと **Undo** ボタンが表示される場合があります。完了時にすべての変更について **Keep** または **Undo** を選択できるため、作業中に選択する必要はありません。

7. Copilot の指示に従い、**Continue** を選択してテストを実行します。

   ![テスト実行の確認を求める Copilot Chat ダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したりテストが失敗したりする場合があります。問題ありません。Copilot はコード生成とテストを反復し、エラーが検出されなくなるまで作業します。

   ![Copilot エージェントモードの完了したチャットセッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 潜在的な問題がないか、生成されたコードを確認します。

> [!CAUTION]
> Copilot またはほかの AI ツールが生成したコードは常にレビューすることが重要です。

10. 実行中の Web サイトが表示されているブラウザーに戻り、新機能を確認します。
11. 動作とコードを確認できたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェントモードを使用して Tailspin Toys Web サイトに新機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot エージェントモードが UI とデータ層にまたがる新機能を実装する方法。
- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定して一貫性のある変更を行う方法。
- コードベースにマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする方法。

次は [Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス確認演習 - ページネーションの実装

ゲーム数が増えるにつれて、ページネーションが必要になります。この演習で学んだスキルを使って、ページネーションを実装するよう Copilot に依頼します。考慮事項は次のとおりです。

- 既存のベストプラクティスと既存の命令ファイルに従う。
- ページサイズをユーザーが選択できるようにするか固定するかなど、ページネーションの実装方法を決める。
- プロンプトに、実装に必要なガイダンスを記載する。
- Copilot に変更とコンテキストを提供して反復する必要がある場合があります。これは Copilot と作業する通常のフローです。

## リソース

- [Copilot の ask、edit、agent モード: 目的と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
