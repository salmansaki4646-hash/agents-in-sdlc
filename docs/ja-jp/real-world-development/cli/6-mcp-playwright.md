---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに説明したとおり、コードを書くことだけが目的ではありません。データや外部サービスを扱い、Copilot が利用できる追加の自動化手段も用意する必要があります。ここで MCP server が役立ちます。MCP server を使うと、Copilot は CLI に組み込まれた機能に限定されず、さらに多くのツールとサービスを利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) とは何か、および Copilot CLI がこれをどのように使用するかを理解する。
- Playwright MCP server がまだ利用できない場合は追加する。
- agent にブラウザーを操作させ、フィルタリング機能を確認するよう依頼する。

## シナリオ

unit test と end-to-end テストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。作業中の Web サイトをユーザーと同じように Copilot に操作させることで、変更の自動化を進め、更新が期待どおりに動作するという確信を高めたいと考えています。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI agent が外部ツールやサービスと通信する方法を提供します。MCP を使用すると、AI agent は外部ツールやサービスとリアルタイムに通信できます。これにより、最新情報にアクセスし、開発者の代わりに操作を実行できます。

これらのツールやリソースには MCP server を通じてアクセスします。MCP server は、AI agent と外部ツールやサービスの橋渡しとして機能します。各 MCP server は、AI agent がアクセスできる異なるツールとリソースのセットを表します。

代表的な既存 MCP server は次のとおりです。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、pull request を管理する API にアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

ほかにも多数の MCP server を利用できます。GitHub は、エコシステムの発見性とコントリビューションを高めるために [MCP registry][mcp-registry] を提供しています。

> [!CAUTION]
> MCP server は、プロジェクトのほかの依存関係と同じように扱ってください。使用前にソース コードを確認し、公開元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は、追加して Copilot がユーザーと同じように Web サイトを操作できるようにします。

> [!NOTE]
> Playwright MCP が Copilot CLI ですでに設定済みの場合は、セットアップ手順をスキップして次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI に次のコマンドを入力して、MCP server 追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` を入力し、<kbd>Tab</kbd>を押します。
4. **STDIO** サーバー タイプを <kbd>Enter</kbd>で確認し、<kbd>Tab</kbd>を押します。
5. 次の内容を **Command** ダイアログに貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP server を保存します。
7. <kbd>Esc</kbd>を押して MCP ダイアログを終了します。

## Copilot に Playwright を使って機能を確認させる

これまで、機能が期待どおりに動作することを手動で確認しました。ここでは、Copilot で利用できる Playwright MCP server を使って同じ確認を行います。

1. 次のプロンプトを使い、Copilot に Playwright MCP server を使った機能検証を依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常 Copilot は自分で MCP server の使用を判断できるため、明示的に指示する必要はありません。ただし、使用すべき tool を開発者が把握している場合は、正しい方向へ案内することも有効です。一貫性が高まり、不要なトークン消費も抑えられます。

2. Copilot がブラウザー内で実行する各ステップを確認し、機能が動作することを検証します。
3. レポートを読み、すべて期待どおりに動作するか確認します。

Copilot は server を起動し、Playwright を使って Web サイトを操作し、server を停止し、レポートを提示します。

## まとめと次のステップ

おめでとうございます。Copilot CLI から Playwright MCP server を使用し、実際のブラウザーで機能を確認しました。振り返ると、次のことを行いました。

- Model Context Protocol (MCP) とは何か、および Copilot CLI がこれをどのように使用するかを学んだ。
- Playwright MCP server が利用できなかった場合に追加した。
- agent にブラウザーを操作させ、フィルタリング機能を確認させた。

次は、skill とブラウザー tool を専門的な役割に統合する [QA custom agent を作成][next-lesson]します。

## リソース

- [MCP の概要と注目されている理由][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
