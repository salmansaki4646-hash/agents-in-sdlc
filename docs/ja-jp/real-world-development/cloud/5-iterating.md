---
title: "演習 5: GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot に、ユーザー体験の改善と機能追加を目的としたいくつかのタスクを依頼しました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能の構築、ハイコントラストモードやライトモードの切り替えを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックして作業を改善します。

### シナリオ

繰り返し説明したとおり、生成 AI が加わっても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスを実行する必要があります。このため、チーム全体にレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能を作成する GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot クラウドエージェント

Copilot クラウドエージェントは監督なしで非同期にタスクを実行するため、安全を確保するためのセキュリティ制約が設けられています。

- Copilot はリポジトリに対して読み取り専用でアクセスし、コード用に使用するブランチへの書き込み権限のみを持ちます。
- クラウドエージェントは GitHub Actions 内で実行され、作業用の個別の一時的環境を作成します。
- GitHub Actions ワークフローを実行する前に、人間の承認が必要です。
- MCP サーバーを含め、[外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントを確認する

GitHub Copilot クラウドエージェントが生成した最初のプルリクエスト、コードへのドキュメント追加から確認します。github.com の標準的な PR インターフェイスで作業します。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。これは、既定で外部リソースへのアクセスが制限されており、外部 MCP サーバーへの呼び出しも含まれるため、**想定される動作**です。[Copilot クラウドエージェントのファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択してプルリクエスト一覧を開きます。
3. **Add missing documentation** またはそれに近いタイトルのプルリクエストを開きます。

> [!NOTE]
> Copilot がまだタスクを実行中の場合、プルリクエストには **[WIP]** フラグが表示されます。その場合は Copilot が作業を完了するまで待ちます。数分かかるため、休憩するか、学んだ内容を振り返ってください。

4. 準備ができたら、**Files changed** タブを選択して変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しい TSDoc ドキュメントコメントやその他のドキュメントを含む更新後のコードを確認します。正確な変更内容は異なる場合があります。

    変更を確認するときは、TSDoc ドキュメントコメント、TypeScript の規約、コメントヘッダーを探します。これらは演習 2 の冒頭で確認したカスタム命令ファイルに由来します。

6. 更新を確認して問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. 承認待ちのワークフローがあることを示すインジケーターが表示されます。
8. ワークフローが承認待ちの場合、**Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. プルリクエストの Checks セクションでワークフローのキューに登録されます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot との作業は一方通行ではありません。プルリクエスト内で、チームメンバーをタグ付けするのと同じように Copilot をコメントでタグ付けしたり、コードのインラインコメントからフィードバックしたりできます。Copilot はコメントを検出し、新しいセッションを開始して対応します。結果は固定されないため、依頼する文章を一律に指定できません。Copilot に更新を依頼する例は次のとおりです。

- 各コードファイルの先頭に、その目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScript ファイルと Astro ファイルに TSDoc ドキュメントコメントを追加する。
- Astro アプリの構造を説明した README を作成する。

1. 生成されたドキュメントに変更を依頼するコメントを追加し、ほかのユーザーと同じように **@copilot** をタグ付けします。上記の例またはコードベースで確認したいほかのドキュメント改善を依頼します。
2. **View Session** を選択して Copilot の作業を確認します。更新を行う新しいセッションが開始されます。
3. **Back to pull request** を選択してプルリクエストに戻れます。

    ![プルリクエストに戻る画面](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、プルリクエストに新しいコミットが表示されます。
5. **Files changed** タブを選択して変更を確認します。

満足できるまで反復できます。満足したら、ドラフトの PR をレビュー可能な状態に変更し、main ブランチにマージします。

![PR をレビュー可能な状態に変更する画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能を確認する

ゲーム詳細ページで関連ゲームを表示する Issue に対して Copilot が生成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** またはそれに近いタイトルの PR を選択します。
4. **Files changed** タブを選択して生成されたコードを確認します。
5. 更新を確認して問題がなければ、**Conversation** タブに戻って下にスクロールします。
6. 承認待ちのワークフローがあることを示すインジケーターが表示されます。
7. ワークフローが承認待ちの場合、**Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

8. プルリクエストの Checks セクションでワークフローがキューに登録されます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
9. **省略可能:** Codespaceでこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace を開き、ターミナルで次のコマンドを実行します (`<branch-name>` は Copilot が作成したブランチ名、例: **copilot/fix-8** に置き換えます)。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同様に、Copilot クラウドエージェントと反復的に作業して更新を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメントヘッダーや TSDoc ドキュメントコメントを追加したりできます (カスタム命令の更新前にタスクを割り当てたことを思い出してください)。前と同様に、**Conversation** タブで新しいコメントを追加して依頼すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能を確認する

最後に、カスタムアクセシビリティエージェントで実装したアクセシビリティ機能を確認します。この PR には、演習 3で割り当てたハイコントラストモードと、演習 4で Mission Controlから依頼したライトモードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** またはそれに近いタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストには **[WIP]** フラグが表示されます。その場合は Copilot が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して生成されたコードを確認します。
5. 特に次の点に注意して実装を確認します。
   - モードを切り替えるトグル UI コンポーネント。
   - ユーザー設定を永続化するローカルストレージの使用。
   - ハイコントラストモードとライトモードの CSS またはスタイル変更。
   - アクセシビリティ属性 (ARIA ラベル、キーボードナビゲーションなど)。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新を確認して問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. 承認待ちのワークフローがあることを示すインジケーターが表示されます。
8. ワークフローが承認待ちの場合、**Approve and run workflows** を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. プルリクエストの Checks セクションでワークフローがキューに登録されます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
10. **省略可能:** Codespaceでこのブランチに切り替えてアクセシビリティ機能を手動でテストできます。Codespace を開き、ターミナルで次のコマンドを実行します (`<branch-name>` は Copilot が作成したブランチ名に置き換えます)。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイコントラストモードとライトモードの切り替えをテストして、期待通り動作し、ページの再読み込み後も設定が維持されることを確認します。

カスタムアクセシビリティエージェントが、アクセシビリティのベストプラクティスに従ってこれらの機能を実装するよう Copilot をガイドしたことに注目してください。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** をタグ付けして更新を依頼できます。

## 省略可能な演習 - 委任を続ける

クラウドエージェントは、実際のバックログ項目を任せてほかの作業に集中できる場合に最も効果的です。この習慣を身につけるために、リポジトリに追加の Issue を作成し、Copilot に割り当てます。例は次のとおりです。

- ゲーム詳細ページに支援者向けの関心登録フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

クラウドエージェント ハーネスを完了しました。このレッスンでは次のことを行いました。

- 後でクラウドエージェントの出力に影響するカスタム命令ファイルを確認しました。
- Copilot クラウドエージェントに Issue を割り当て、環境のセットアップ、計画、非同期の実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して使用し、ハイコントラストモードとライトモードの切り替えを追加しました。
- Copilot エージェントページを Mission Controlとして使用し、アクセシビリティセッションを実行中に監視および操作しました。
- クラウドエージェントのプルリクエストをレビューして反復し、変更依頼には `@copilot` をタグ付けし、ワークフローを承認しました。

## レビューと次のステップ

クラウドエージェント ハーネスを完了しました。引き続き確認する場合は、ほかのハーネスでここで実践した操作を補完できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — ターミナルから 2つのレビュー済み変更を提供します。Plan モードと Autopilot モード、エージェントスキル、カスタム QA エージェント、Playwright MCP、Agent Merge を使用し、必要に応じてクラウドエージェントへの `/delegate` ブリッジを利用します。

自分のリポジトリでは、次のアイデアを試せます。

- リファクタリングまたはテストカバレッジの Issue をクラウドエージェントに割り当てる。
- 別の領域用のカスタムエージェントを作成する。
- 別のスタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントの概要][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップ ワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot クラウドエージェントのファイアウォール設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
