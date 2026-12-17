---
title: "演習 4 - カスタムエージェント"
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

## シナリオ

Tailspin Toys は、視覚能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームにアクセスできるよう取り組んでいます。最近のフィードバックでは、テキストと背景のコントラストが十分でないため、現在のダークテーマを読みにくいと感じるユーザーがいることがわかりました。このアクセシビリティ上の課題に対処するため、デザインチームはユーザーがオンとオフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。カスタムエージェントを使用して機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティカスタムエージェントを確認する。
- Copilot Chatでアクセシビリティエージェントを使用してハイコントラストモードを実装する。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容を確認して、Copilot のガイダンスとなる仕組みを理解します。

Codespace に戻り、ターミナルを開いて `main` からアクセシビリティ作業用の新しいブランチに切り替えます (演習 3のフィルタリング PRとは分離します)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` フィールドと `description` フィールドを含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` フィールドと `description` フィールドを含むフロントマターが必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトのコード生成時の主要な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違いの一覧。

## Copilot Chatでカスタムエージェントを使用する

VS Code は `.github/agents` に定義されたすべてのカスタムエージェントを Copilot Chat ビュー下部のエージェントドロップダウンに表示します。カスタムエージェントを選択すると、チャット セッションをそのエージェントの命令とツールにスコープできます。

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を開始する前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。

1. Chat ビューのエージェントドロップダウンで、選択されていない場合は **Agent** を選択します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. チャット ビュー下部のエージェントドロップダウンを選択します (現在のエージェントが表示され、既定では **default** です)。
3. 利用可能なエージェントの一覧から **Accessibility agent** を選択します。
4. アクセシビリティエージェントに次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を開始し、コードベースを調査して変更案を提示し、プロジェクトファイルを編集します。各編集はチャット内にファイル パスと差分として表示され、レビューできます。
6. 編集が適用されると、**Files changed** インジケーターが更新され、このセッションでエージェントが変更したファイルを確認できます。

> [!NOTE]
> 作業には数分かかる場合があります。Copilot はリポジトリに実際の変更を加え、作業中に Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

この進行中の作業は次の演習で確認し、方向付けます。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域向けに作られた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使用すると、チームの専門知識と標準を再利用可能なエージェントにコード化して、特定の作業をより効果的に実行できます。

次の概念を確認しました。

- カスタムエージェントの定義方法。
- Copilot Chat エージェントモードでカスタムエージェントを使用する方法。

次は、変更を確認しながら[エージェントの作業を監視および操作][next-lesson]し、同じセッションにライトモード切り替えを追加します。

## リソース

- [カスタムエージェントの概要][custom-agents]
- [IDEでカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
