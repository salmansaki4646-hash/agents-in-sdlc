---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

技術的負債に苦労していない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなかったためにバックログに残っている機能リクエストなどがあります。GitHub Copilot のクラウドエージェントは、コードの更新や機能追加などのタスクを自律的に実行できます。エージェントは作業を完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、手間のかかるタスクを任せられるため、開発プロセスが加速し、開発者はより大きな課題に集中できます。

Copilot クラウドエージェントでは、次の操作を確認します。

- コード生成環境のカスタマイズ。
- 操作の安全な実行。
- 範囲を明確にした Issue の重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。当初このサイトを作成した委託開発者はドキュメントを不完全な状態に残しており、実際にはほとんどありません。最初のステップとして、アプリケーションのすべてのエクスポートされた関数に TSDoc ドキュメントコメントを追加することを検討しています。

さらに、デザインチームはゲームの検索性向上に取り組んでいます。各ゲームの詳細ページに、同じカテゴリのほかのタイトルである関連ゲームを表示し、ユーザーがブラウズを続けられるようにしたいと考えています。現時点では洗練された実装は不要で、UX の受け入れテストに使用できるものが必要です。これはブロッカーですが、現在は優先度の高い Issue がほかにあります。

これらは、優先度を下げられがちなタスクの例であり、Copilot クラウドエージェントへの割り当てに適しています。クラウドエージェントは非同期に作業できるため、開発者はほかの作業に集中した後、Copilot の成果をレビューして期待通りか確認できます。

## GitHub Copilot クラウドエージェントの概要

[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue の割り当て](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で利用できます。割り当てられると、Copilot は進捗を追跡するドラフトプルリクエストを作成し、環境をセットアップしてタスクの作業を開始します。実行中または完了後に Copilot のセッションを確認できます。提案された解決策のレビュー準備が整うと、プルリクエストでレビューを依頼します。

## 明確なスコープを持つ命令の重要性

GitHub Copilot を使用する場合も考える必要があります。単純に見える操作でも、詳細を確認すると複雑になることがあります。[Copilot クラウドエージェントでタスクをスコープ設定する際には注意が必要です][cloud-agent-best-practices]。AI ペアプログラマーのように扱い、段階的に作業し、学び、実験し、必要に応じて調整してください。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習ではカスタム命令と Copilot のガイダンスについて確認しました。カスタム命令のハンズオン演習を完了していれば `.github/copilot-instructions.md` の動作を確認しています。完了していない場合でも、ここで簡単に確認できます。Copilot クラウドエージェントに作業を割り当てる前に、このリポジトリに含まれる命令ファイルを読み取り専用で確認し、後から影響を確認できるようにします。

リポジトリの GitHub Web UI または実行中の Codespaceで、次のファイルを開きます。

- `.github/copilot-instructions.md` - 特に TypeScript の規約と TSDoc ドキュメントコメントに関する **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md` - `**/*.test.ts` ファイルに命令の適用範囲を限定する `applyTo` フロントマターを確認します。

次のセクションで `Code lacks documentation` Issue をクラウドエージェントに割り当てるときに、生成されるプルリクエストで TSDoc ドキュメントコメント、TypeScript の規約、コメントヘッダーを確認してください。これらは命令ファイルに由来します。この点は後の演習でプルリクエストをレビューする際にも確認します。

## Copilot クラウドエージェントの開発環境を設定する

コードを作成するには、作成者を問わず特定の環境と、正常な状態を確認するセットアップスクリプトが必要です。SWE と同様にタスクを実行する Copilot に作業を割り当てる場合も同じです。

クラウドエージェントは作業環境として [GitHub Actions][github-actions]を使用します。[特別なセットアップ ワークフロー][setup-workflow]を作成し、作業開始前に実行される `.github/workflows/copilot-setup-steps.yml` を設定して、この環境をカスタマイズできます。これにより、必要な開発ツールと依存関係にアクセスできます。このワークショップでは事前に設定されており、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用ブラウザー バイナリ、単一の Astro アプリで使用する移行済みかつシード済みの SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローファイルですが、重要な点がいくつかあります。

- `copilot-setup-steps` という 1つのジョブが含まれています。このジョブは、Copilot がプルリクエストの作業を開始する前に GitHub Actionsで実行されます。
- `workflow_dispatch` トリガーは、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずに、ワークフローが正常に実行されるかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古くなっているか、そもそもありません。これは未解決になりがちな技術的負債で、生産性を低下させ、コードベースの保守や新しい開発者のチーム参加を難しくします。Copilot はドキュメント作成を得意としており、この Issue は Copilot クラウドエージェントに割り当てるのに適しています。バックグラウンドで必要なドキュメントを生成します。後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して新しい Issue を作成します。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot 割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの、新しく生成されたプルリクエスト (PR) を開きます。リストに新しい PR が表示されない場合は、しばらく待ってからブラウザーを更新します。
12. 数分後、Copilot が Todo リストを作成したことが表示されます。

> [!NOTE]
> Copilot の Todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境を作成し (前述のワークフローを実行)、プロジェクトを分析し、問題への最適なアプローチを決定しています。

13. リストと実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールすると、Copilot が作業を開始したことがわかります。
15. **View session** ボタンを選択します。

  ![Copilot セッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターが表示されるまでブラウザーの更新が必要な場合があります。

16. リアルタイムセッションをスクロールして、Copilot がどのように問題を解決するか確認します。コードを調査し、状態を理解し、計画を検討し、必要に応じて一時停止してコードを作成します。

作業には数分かかります。Copilot クラウドエージェントの主な目的は、非同期でタスクを実行し、ほかの作業に集中できるようにすることです。この機能を活用し、次のタスクを Copilot に割り当てる間、アプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲーム セクションを追加する

GitHub Copilot クラウドエージェントの利点は作業を分担できることです。デザインチーム向けに関連ゲーム セクションを追加する作業に時間がかからなくても、その時間をほかのタスクに使えます。Copilot クラウドエージェントに割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Show related games on the game details page` に設定します。
6. **Description** を次のように設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択します。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、Issue の最初のコメントに Copilot が作業中であることを示す 👀 が表示されます。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

2つ目のリクエストに Copilot が取り組んでいます。Copilot クラウドエージェントは SWE と同様に作業するため、積極的に監視する必要はありません。完了後にレビューします。次はカスタムエージェントの作成と使用について確認します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot クラウドエージェント][copilot-agents]を確認しました。クラウドエージェントでは、Issue を Copilot に割り当てて非同期に作業させることができます。技術的負債への対応、新機能の作成、フレームワーク移行の支援に使用できます。

次の概念を確認しました。

- コード生成環境のカスタマイズ。
- 操作の安全な実行。
- スコープが明確な Issue の重要性。
- Issue を Copilot に割り当てる方法。

クラウドエージェントがバックグラウンドで作業している間に、カスタムエージェントの作成と使用に取り組みます。[Copilot クラウドエージェントは MCP サーバーも使用][cloud-agent-mcp]でき、カスタム命令も利用できます。

## リソース

- [Copilot クラウドエージェントの概要][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップ ワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
