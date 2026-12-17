---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルタリング機能を作成しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認します。アプリを自分で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーを操作させて機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot に新しいツールを追加する仕組みを学ぶ。
- ワークスペースに Playwright MCP サーバーを追加する。
- ブラウザーでフィルタリング機能を手動テストするよう Copilot に依頼する。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成する。

## Model Context Protocol (MCP)とは

エージェントモードは、エディターの外部にアクセスできるとより強力になります。Model Context Protocol (MCP) は、そのための標準的な方法です。エージェントが外部ツールやサービスと通信できます。

![エージェントモードの内部動作と、MCP サーバーや VS Code 拡張機能が提供するツールを含むコンテキスト、LLM、ツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使用すると、リアルタイムで外部ツールやサービスと通信し、最新情報へのアクセス (リソース) やユーザーの代行操作 (ツール) が可能になります。

これらのツールとリソースは MCP サーバーを介してアクセスされます。MCP サーバーは AI エージェントと外部ツールやサービスの橋渡しです。既存の API や NPM パッケージなどのローカルツールとの通信を管理します。各 MCP サーバーは、エージェントがアクセスできるツールとリソースの異なるセットを表します。

よく使用される MCP サーバーの例は次のとおりです。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API セットへのアクセスを提供します。リポジトリ作成、既存リポジトリ更新、Issue とプルリクエスト管理などの操作ができます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使用したブラウザー自動化機能を提供します。Web ページの移動、フォーム入力、ボタンの選択などができます。

ほかのツールやリソースへのアクセスを提供する MCP サーバーは多数あります。GitHub はエコシステムの検出性と貢献を高めるために [MCP レジストリ](https://github.com/mcp)を提供しています。

> [!CAUTION]
> セキュリティについては、MCP サーバーをプロジェクトのほかの依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を検討してください。信頼できる MCP サーバーのみを使用し、機密リソースや操作へのアクセス権は慎重に付与してください。

## MCP 設定を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用可能な MCP サーバーを設定します。

1. Codespaceで `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されているはずです。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクトテンプレートに含まれているため、前の演習で Copilot はバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用するためローカルへのインストールは不要です。VS Code は HTTP 経由で接続し、Copilot がツールを初めて使用する際に GitHub の認証を行います。

## Playwright MCP サーバーを追加する

次に 2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot に制御可能なブラウザーを提供し、機能テストに使用できます。

1. `.vscode/mcp.json` に `github` と並べて `playwright` エントリを追加し、次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル**サーバーです。`npx @playwright/mcp@latest` を実行して VS Code がローカルマシンで起動します。`--headless` フラグはブラウザーを表示ウィンドウなしで実行するため、デスクトップのない Codespaceで必要です。

> [!NOTE]
> Tailspin Toys プロジェクトでは Playwright をエンドツーエンドテストに使用しているため、必要なブラウザーは通常すでにインストールされています。後でブラウザーがないと Copilot が報告した場合は、`npx playwright install chromium` を実行して再試行してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**オンデマンド**で起動します。Copilot がサーバーのツールを初めて必要とすると、VS Code がサーバーを起動し、信頼を確認します。

1. `.vscode/mcp.json` の `playwright` エントリ上部に表示される **Start** を選択し、サーバーを起動して設定が正しいことを確認します。
2. VS Code がサーバーを信頼するか確認を求めた場合は、設定を確認して信頼を選択します。

手動での起動は省略できます。省略した場合は、次の手順で Copilot がツールを初めて使用する際に VS Code がサーバーを起動し、信頼の確認を求めます。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]は Copilot に操作可能な実ブラウザーを提供します。ユーザー自身がアプリを操作する代わりに、エージェントがページを開き、移動し、フィルターを適用し、結果を確認して報告できます。会話を離れずに機能が期待通り動作することを確認する最も迅速な方法です。

内部では、Playwright MCP サーバーはスクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使用します。エージェントはボタン、リンク、リスト項目など、支援技術と同じラベル付き構造要素を解析します。そのため、簡単な機能確認が軽量なアクセシビリティ確認にもなります。

サーバーとアプリを接続した状態で、作成したフィルタリング機能を Copilot にテストさせます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを介してブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ基準と照らして確認します。問題がある場合はフォローアップ質問を送るか、プルリクエストを作成する前に修正を依頼してください。

> [!NOTE]
> このテストではアプリを `http://localhost:4321` で起動しておく必要があります。開発サーバーを停止している場合は、プロンプトを送信する前に再起動してください。Copilot が Playwright MCP サーバーを初めて使用する際はブラウザーのダウンロードが必要な場合があります。ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行して再試行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたため、チームがレビューできるプルリクエストを作成します。最初に `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使用してコミットメッセージを生成します。

   ![Source Control パネルで変更を表示するスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

プルリクエストには github.com、GitHub コマンドライン インターフェイス (CLI) など複数の作成方法があります。すでに GitHub Copilot を使用しているため、PR の作成を Copilot に依頼しましょう。関連 Issue を検索し、関連付けされた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェントドロップダウンで **Agent** を選択し、GitHub ツールを使用できるようにします。
3. PR の作成を Copilot に依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報収集や操作の実行を許可します。GitHub ツールを初めて使用するときは、GitHub の認証を求められる場合があります。指示に従って許可してください。
5. Copilot が Issue を検索し、正しい Issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストを確認しますが、まだマージしないでください。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot に新しいツールを追加する仕組みを学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- 配置前にブラウザーでフィルタリング機能を手動テストする。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成する。

MCP サーバーを使って機能を**テスト**しました。MCP は Copilot を拡張する方法の 1つにすぎません。次は、[カスタムエージェントを作成][next-lesson]して、アクセシビリティレビューなどの集中したタスクを効率化します。

## リソース

- [MCPとは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [GitHub MCP サーバー][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
