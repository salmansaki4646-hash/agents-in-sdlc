---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを定義すると、特定の作業をより効果的に実行するための集中した命令、ベストプラクティス、コーディングパターン、ドメイン固有の知識を Copilot に与えられます。チームは、[WCAG][wcag] 準拠を徹底するアクセシビリティエージェント、安全なコーディングを実践するセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなど、専門知識を再利用可能なエージェントとしてコード化できます。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルの `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML フロントマターと、エージェントの動作、専門知識、命令を定義する Markdown プロンプトがあります。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を伝えます。簡潔に区別すると、**カスタムエージェント**は作業者、**スキル**はツールです。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一環としてスキルやほかのエージェントを連携させるために使用できます。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトをレビューおよび更新します。その作業では、プルリクエストワークフロー スキルやテストの実行と管理を行うスキルなどを呼び出せます。

> [!NOTE]
> カスタムエージェントを作成する唯一の正しい方法はありません。ほかの AI ワークフローと同様に、テストと反復を通して環境やシナリオに合う内容を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

次のことをカスタムエージェントで確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方法。

## シナリオ

Tailspin Toys は、視覚能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームにアクセスできるよう取り組んでいます。最近のフィードバックでは、テキストと背景のコントラストが十分でないため、現在のダークテーマを読みにくいと感じるユーザーがいることがわかりました。このアクセシビリティ上の課題に対処するため、デザインチームはユーザーがオンとオフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。カスタムエージェントを使用して機能を生成します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容を確認して、Copilot のガイダンスとなる仕組みを理解します。

Codespace に戻り、アクセシビリティカスタムエージェントのファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` フィールドと `description` フィールドを含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` フィールドと `description` フィールドを含むフロントマターが必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトのコード生成時の主要な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違いの一覧。

## Issue を作成して割り当てる

Mission Control は、環境内のすべてのエージェントを操作するための中央の場所です。Copilot クラウドエージェントにタスクを割り当てたり、タスクを監視したり、作業を修正して追加ガイダンスを提供したりできます。まず、ハイコントラストモードを作成するタスクを割り当てましょう。

1. リポジトリに移動します。
2. Issues タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して新しい Issue を作成します。
5. **Title** を `Add high contrast mode to website` に設定します。
6. **Description** を次のように設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。
9. カスタムエージェントの一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとアクセシビリティが強調されたクラウドエージェントの割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクの作業を開始します。

## まとめと次のステップ

このレッスンでは、GitHub Copilot の特定のタスクや領域向けに作られた専門 AI アシスタントである[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使用すると、チームの専門知識と標準を再利用可能なエージェントにコード化して、特定の作業をより効果的に実行できます。

次の概念を確認しました。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方法。

ハイコントラストモードの実装に Copilot が取り組む間、[Mission Control からエージェントセッションを監視し操作][next-lesson]する方法に取り組みます。

## リソース

- [カスタムエージェントの概要][custom-agents]
- [組織でカスタムエージェントを使用するための準備][org-custom-agents]
- [エンタープライズでカスタムエージェントを使用するための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot クラウドエージェント][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
