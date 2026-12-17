---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "Plan を使って計画を合意し、issue から Autopilot でフィルタリングを構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

プロジェクトに小さな機能を追加するところから始めました。ところが、大きな変更には、より堅牢なプロセスが必要です。幸い、GitHub Copilot CLI は組織の既存のフローに沿って作業できるよう設計されているため、正しいものを正しい方法で構築できます。このレッスンから、issue を使って新機能を生成し、コードが有効であること、機能が期待どおりに動作することを確認し、最終的にプロジェクトへマージするという、典型的なエージェント駆動の開発プロセスをたどります。

> [!NOTE]
> 機能のワークフローを続ける間は、同じ会話とブランチを使います。通常は、作業するファイルの種類ごとに異なるブランチや pull request を使いますが、ここでは中核となる概念に集中できるよう、作業を省略して進めます。

このレッスンでは、次のことを行います。

- GitHub issue から新しい Copilot 会話を開始する。
- Plan モードで要件を定義する。
- Autopilot モードを使って新機能を実装する。
- コードをレビューする。
- 転送されたブラウザーで機能を手動検証する。

この機能を続ける中で、リポジトリ instructions を更新し、既存の `quality-checks` skill をカスタマイズし、MCP 検証を追加し、QA agent を作成し、機能の PR を作成します。

## シナリオ

Tailspin Toys のカタログは拡大しており、訪問者はゲームをカテゴリとパブリッシャーで絞り込む必要があります。バックログの issue に機能の概要は記載されていますが、カテゴリの組み合わせ方など、コーディング前に合意が必要な詳細があります。Plan モードで判断を解決し、続いて Autopilot を使って範囲を限定した実装を承認します。

## 背景

AI コーディング agent を開発フローに導入しても、基本は変わりません。むしろ、基本は以前にも増して重要になります。多くの開発者は、次のような流れに従います。

1. 必要な作業を記述した issue を起点にする。
2. 作成する内容の計画を立てる。
3. コードを作成してレビューする。
4. テストを実行してコードを検証する。
5. 新しい機能を手動で検証する。
6. pull request を作成する。
7. コードがレビューされ、継続的インテグレーションの処理が成功したら、コードをマージする。

> [!NOTE]
> チームや組織によって、具体的な内容は異なる場合があります。ただし、ほとんどの場合は上記の流れのバリエーションです。

この標準的なアプローチに従うことで、AI が生成したコードが要件を満たし、手作業で作成したコードと同じ検証プロセスを経ることを確認できます。

## 会話モード

**会話モード**は、agent に与える自律性の程度を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd>を押すとモードを切り替えられます。

- **Interactive**: 開発者と agent が連携します。agent は変更案を提示し、続行前に開発者の入力を待ちます。
- **Plan**: agent は最初に計画を作成し、プロジェクト ファイルの編集をブロックします。
- **Autopilot**: agent はコードの作成、テストの実行、タスク完了までの反復を自律的に行います。

最初は Plan モードで開始し、計画をレビューしてから、Autopilot モードで実装します。

## issue から開始する

フィルタリングの作業を開始する前に、Codespace に戻って、リポジトリとターミナルの準備ができていることを確認します。

1. Codespace に戻ります。停止している場合は、続行前に再起動します。
2. star-rating の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルタリング作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を開始します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd>を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd>を押して、すべての issue を表示します。
8. 矢印キーを使い、**Allow users to filter games by category and publisher**という issue をハイライトします。
9. <kbd>C</kbd>を押して issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7`（または類似の番号）が表示されます。`#` を使うと、GitHub の issue または pull request (PR) をコンテキストに取り込めます。

## フィルタリング機能を計画する

計画により、Copilot に作業を任せる前に、機能の実装やタスクの実行方法を定義できます。複雑な作業では、計画に少し時間を費やすことを常にお勧めします。plan mode に切り替え、Copilot に計画を作成するよう依頼します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>を押して Plan モードに切り替えます。プロンプトの下のモード表示に **Plan** が表示されることを確認します。
2. 前の手順で追加した issue の参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot が計画の作成を開始します。まずプロジェクトを調査し、最適なアプローチを決定します。

3. 計画の作成中に、フィルタリング機能の動作方法について Copilot が質問することがあります。開発者の希望に基づいて回答します。正解はありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 上下にスクロールして計画を確認します。
6. Copilot に、開発者の判断と一致しない計画の部分を修正するよう依頼します。

## Autopilot を承認する

計画を作成してレビューしたので、実装します。autopilot を使って Copilot に任せましょう。

autopilot では、タスクが完了したと判断するまで Copilot が問題を反復的に解決します。

1. **Accept plan and build on autopilot (recommended)**、またはインストールされているバージョンで類似したラベルのオプションを選択します。
2. プロンプトの下のモード表示に **Autopilot** が表示されることを確認します。
3. Copilot が確定済みの計画に沿って反復処理を行い、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認により実装が直ちに開始されるため、最初に計画をレビューしてください。Copilot が依存関係の不足やポートの競合を報告した場合は、チェックを完了したものとして扱う前にセットアップの問題を解決します。

## 実装をレビューして検証する

コードが生成されたら、ほかのコードと同様に、マージ前にレビューする必要があります。コードをレビューするとともに、サイトを起動して問題がないことを確認します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd>を押して Interactive モードに切り替えます。モード表示に **Plan** または **Autopilot** が表示されなくなることを確認します。
2. `/diff` を入力し、フィルタリングの実装とテストを確認します。
3. 結果を issue と計画中に行った判断と比較します。
4. コードのレビューが完了したら、<kbd>Esc</kbd>を押して diff 表示を終了します。
5. プロジェクトのチェック出力を確認し、Copilot に失敗の解決を依頼します。

## 新しい機能を確認する

コードは問題なさそうです。しかし、実行できるでしょうか。前回と同じ方法でアプリを起動し、Codespaces の転送ポートからサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. カテゴリ フィルター、パブリッシャー フィルター、および計画で合意した組み合わせを試します。
4. リセット動作と空結果の動作が、issue と開発者の判断に一致することを確認します。
5. Codespace に戻り、Copilot に起動した dev server の停止を依頼します。

## まとめと次のステップ

異なる会話モードを使って、機能を構築およびレビューしました。このレッスンでは、次のことを行いました。

- GitHub issue から新しい Copilot 会話を開始した。
- Plan モードで要件を定義した。
- Autopilot モードで新機能を実装した。
- コードをレビューした。
- 転送されたブラウザーで機能を手動検証した。

次は、[custom instructions を使用][next-lesson]して、文書化されたプラクティスにコードが従うように、コード生成について詳しく確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI のコマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
