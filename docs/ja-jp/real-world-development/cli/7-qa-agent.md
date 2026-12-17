---
title: "レッスン 7 - QA agent を作成して使用する"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動チェックを実行し、Playwright MCP を使ってブラウザーでフィルタリング画面を確認しました。ここでは、明確に定義された QA プロセスを持つ custom agent にこれらの機能を統合します。

このレッスンでは、次のことを行います。

- custom agent が instructions、skills、MCP tools と連携する仕組みを確認する。
- 再利用可能な品質保証プロファイルを作成して確認する。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューする。

## シナリオ

Tailspin Toys は、pull request (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーの動作を一貫してレビューしたいと考えています。custom agent はその QA プロセスを調整し、再利用可能なレポートを提供できます。

## Custom agent とは

custom agent は、Markdown プロファイルで定義する Copilot の専門化されたバージョンです。プロファイルには、agent の目的、instructions、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまで使用したカスタマイズには、それぞれ異なる役割があります。リポジトリ instructions はチームの標準を記述します。`quality-checks` skill は繰り返し実行可能なチェックをまとめます。Playwright MCP はブラウザー tool を提供します。QA プロファイルは、これらの機能を使って要件を評価し、結果を報告する方法を Copilot に指示します。これらの機能を置き換えるものでも、別の会話を必要とするものでもありません。

## QA プロファイルを作成する

機能の PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルには、QA が実行するチェックと、守るべき境界を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. default agent に新しい custom agent の作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しい agent を使用する前に、プロファイルを確認し、Copilot が意図した QA ワークフローと境界を反映していることを確認します。これにより、不完全または範囲が広すぎる agent が、検証のみを目的としているときに機能へ変更を加えることを防ぎます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、含めることで agent に明確な表示名を付けられます。
3. プロファイルの instructions を読み、QA が要件から開始し、リポジトリ instructions に従い、`quality-checks` skill を実行し、Playwright MCP を使用することを確認します。
4. QA が裏付けとなる証拠を報告し、実装コードを変更する前に確認を求め、変更をコミットしたり pull request を作成したりしないことを確認します。
5. 生成されたプロファイルに責務または境界の欠落がある場合は、続行前に default agent に修正を依頼します。

## issue に照らして QA を実行する

Copilot CLI は会話の開始時にプロジェクト agents を読み込みます。プロファイルを作成した後、同じフィルタリングの会話を再開し、issue と計画の判断がコンテキストにある状態で QA を選択します。

1. 次のプロンプトを使って agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成直後の agent は、利用可能な agent の一覧に表示されない場合があります。ただし、agent は存在し、上記のコマンドで有効化できます。

2. QA agent にフィルタリング機能のレビューを依頼するには、次のプロンプトを使用します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent の作業が始まります。
4. 作業が完了したら、提示されたレポートを確認します。

## まとめと次のステップ

再利用可能な専門ロールをワークフローに追加し、その作業を確認しました。このレッスンでは、次のことを行いました。

- custom agent が instructions、skills、MCP tools と連携する仕組みを確認した。
- 再利用可能な品質保証プロファイルを作成して確認した。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューした。

実装、skill の更新、QA プロファイル、テスト、検証レポートは、レビュー可能な状態になりました。次は、[これらを機能の PR に統合し、Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用 custom agents を作成する][create-agents]
- [Custom agent の設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
