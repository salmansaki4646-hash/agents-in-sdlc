---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot クラウドエージェントに、ユーザー体験の改善と機能追加を目的とした 3つのタスクを依頼しました。クラウドエージェントは非同期かつ自律的に作動するよう設計されていますが、タスクを監視できることも重要です。

GitHub.com の[エージェントページ][agents-page]など、クラウドエージェントに割り当てたタスクを管理するツールが多数用意されています。この Mission Controlでは、オープンなプルリクエストを持つすべてのエージェントタスクを確認できます。実行された操作を確認でき、進行中のセッションを方向付けして作業をガイドできます。

このレッスンでは、次のことを行います。

- エージェントページでクラウドエージェントのタスクを監視する。
- 実行中のセッションを方向付けして追加機能をリクエストする。

## シナリオ

ハイコントラストモードを作成するようエージェントに依頼した後、チームはライトモードも追加するとよいと判断しました。サイトのスタイル更新と切り替え機能の追加がすでに進行中だったため、この機能も含めるのが自然でした。エージェントの作業を方向付けし、ハイコントラストに加えてライトモードを追加させます。

## Copilot クラウドエージェントのタスクを確認する

Copilot クラウドエージェントに割り当てられたすべてのタスクの現在の状態を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスク一覧を確認します。割り当てられたタスクには、次のものが表示されます。
    - コードベースのドキュメント更新。
    - ゲームを変更する API の生成。
    - Web サイトへのハイコントラストモードの追加。
3. 実行中のタスクを 1つ選択し、Copilot が実行したタスクを確認します。次のような操作が含まれる場合があります。
    - リポジトリからコードをチェックアウトする。
    - Copilot の環境を作成する。
    - MCP サーバーをセットアップする。
    - 割り当てられたタスクを完了するためのさまざまな手順を実行する。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状態や選択したアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインにも注目します。このペインで、監視対象の PR と変更されたファイルを確認できます。

## クラウドエージェントを方向付ける

アクティブなタスクを確認したので、ハイコントラストモードの作業中にライトモード切り替えを含めるよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。タイトルは Copilot が使用する名前と現在の作業状態によって異なります。

    ![Mission Control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業を開始したことを示すまで、セッションを数分間確認します。次のようなメッセージが表示されたら作業が開始されています。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![クラウドエージェントタスクと Steer active session while copilot is working ダイアログが強調されたエージェントページの画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業フローに反映することを確認します。

## Copilot に作業を任せる

前と同様に、Copilot が更新されたタスクに取り組みます。メッセージ送信時に実行中だった作業を完了した後、新しいリクエストを作業フローに組み込みます。

完了には数分かかります。ここで作業を中断し、ここまでに学んだことを振り返るよい機会です。

## まとめと次のステップ

このレッスンでは、GitHub Copilot クラウドエージェントのタスクを監視・操作する中央ハブである Copilot エージェントページを確認しました。この Mission Controlで、アクティブなタスクと完了したタスクをすべて追跡し、実行内容を確認し、進行中のタスクのスコープを変更したり追加ガイダンスを提供したりできます。

次の概念を確認しました。

- Mission Control とエージェントページを使ってクラウドエージェントのタスクを監視する。
- 実行中のセッションを方向付けて追加機能をリクエストする。

Copilot がアクセシビリティ機能の作業を完了したため、作成したプルリクエストを反復的に改善する作業に[取り組みます][next-lesson]。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントの概要][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
