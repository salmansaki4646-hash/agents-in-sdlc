---
title: "レッスン 9 - GitHub Copilot CLI の slash command"
description: "コンテキスト管理、モデル選択、セッション共有、任意の cloud delegation のための slash command を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI には多数の slash command が用意され、ツールとの対話に使用できます。これらのコマンドは高度な機能、内部情報、追加の設定オプションを提供します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などのコマンドを使用しました。ここでは、ほかの便利なコマンドを確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使って、Copilot が会話コンテキストを管理する仕組みを確認する。
- `/model` を使って、利用可能なモデルを確認する。
- `/share` がセッションをエクスポートまたは共有する方法を学ぶ。
- 並列作業、worktree、[Copilot cloud agent][about-cloud-agent]への委任に使用する任意のコマンドを確認する。

## シナリオ

中核となる CLI ワークフローは完了しました。ここでは、コンテキスト管理、モデルの切り替え、セッション共有、および任意で作業を [Copilot cloud agent][about-cloud-agent] に委任するなど、追加の機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクを扱う場合、モデルの最大 context window に達することがあります。Copilot CLI は必要に応じて会話を自動的に compact します。また、slash command を使って自分で確認または compact できます。

1. Codespace に戻り、まだ開いていない場合はリポジトリのルートから Copilot CLI を開始します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、および system instructions、tools、messages、空き領域でコンテキストがどのように分割されているかを確認します。
4. 会話を compact します。

   ```plaintext
   /compact
   ```

5. `/context` をもう一度入力し、結果を比較します。会話がすでに小さい場合は、大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI は context window がいっぱいになると、コンテキストを自動的に compact します。タイミングを自分で選ぶ場合は `/compact` を使用します。無関係なタスクに切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野が異なり、開発者ごとに好みも異なります。Copilot CLI では、利用可能なモデルを一覧表示し、使用するモデルを選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況の情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選択するか、<kbd>Esc</kbd>を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学びを共有することで、AI tool の使い方を全員が改善できます。`/share` コマンドは、セッションを Markdown または HTML ファイルにエクスポートし、共有可能なリンクを作成するか、GitHub gist を公開できます。

1. `/help` を入力し、インストールされているバージョンの `/share` オプションを確認します。
2. このセッションを共有する場合は、ローカル Markdown エクスポートには `/share file` など、目的に合う保存先を選択します。
3. 誰かに送信したり公開したりする前に、エクスポートされた内容を確認します。セッション エクスポートには、プロンプト、応答、プロジェクトの詳細が含まれることがあります。

リンクや gist の公開は任意です。チームが共有する意図のないリポジトリや会話の内容は公開しないでください。

## 任意: 拡張または委任する

ワークショップの中核となる内容は完了です。Copilot CLI は、大規模なタスク向けのコマンドも提供します。

- `/fleet` は、独立したサブタスクを subagent に分割し、並列実行できます。
- `/worktree` は、別のタスク用に隔離された Git worktree を作成できます。
- `/delegate` は、タスクを Copilot cloud agent に送信します。agent は非同期で作業し、pull request を作成する場合があります。

これらのコマンドは、追加の worktree またはリモート作業を生成する可能性があるため任意です。試す前に、新しくスコープが明確なタスクを開始し、通常のワークフローで結果を確認してください。非同期 agent 作業について詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI の slash command を使うと、設定、セッション共有、内部で起きている処理の確認ができます。このレッスンでは、次のことを行いました。

- `/context` と `/compact` を使って、Copilot が会話コンテキストを管理する仕組みを確認した。
- `/model` を使って、利用可能なモデルを確認した。
- `/share` がセッションをエクスポートまたは共有する方法を学んだ。
- 並列作業、worktree、cloud agentへの委任に使用する任意のコマンドを確認した。

Copilot CLI にはほかにも多数の slash command があり、確認できる機能もまだあります。最後に、[学習内容を振り返り][next-lesson]、学習を継続するための次のステップを確認してワークフローを締めくくります。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
