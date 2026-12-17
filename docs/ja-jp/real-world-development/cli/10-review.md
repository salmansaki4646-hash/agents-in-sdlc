---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 件の pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使用し、継続的な Tailspin Toys ワークフローを進めました。具体的には次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、用意されたフィルタリング issue を見つけました。
- star rating を追加し、転送されたブラウザーで結果をレビューし、最初の pull request (PR) を手動でマージしました。
- フィルタリング issue を起点に、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューしました。
- custom instructions で agent を導き、既存の `quality-checks` skill をカスタマイズして unit test、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを確認しました。
- 品質保証 (QA) custom agent を作成して選択し、要件、カバレッジ、skill の結果、ブラウザーの証跡を評価しました。
- 完全なフィルタリング変更を確認し、フィルタリング PR に対して Agent Merge を承認しました。
- コンテキスト、モデル、共有、任意の cloud delegation のための slash command を確認しました。

## 作成した成果

ワークショップには 2 つの PR マイルストーンがあり、それぞれ更新済みの `main` から個別のブランチで作成します。

1. **Star ratings:** ゲーム カードに既存の `starRating` と明示的な「未評価」状態を表示します。
2. **Filtering and quality workflow:** フィルタリングを実装し、instructions を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを含めます。

フィルタリングの計画から PR の作成まで、同じ会話とブランチを使用しました。ワークショップを効率化するため、この作業を 1 件の PR にまとめました。

## 検証のさまざまな方法

コードを複数の方法で確認しました。自動テスト、自分で行うブラウザー検査、MCP を介した Copilot のブラウザー検査です。`quality-checks` skill は unit test、lint、型チェックを実行し、新しい形式でレポートしました。QA は、PR を作成する前に、これらの結果を要件とテスト カバレッジのレビューと組み合わせました。

追加するテストは本当の不足を埋めるものにしてください。新しいテストを必要としない QA の実行は正しい場合があります。マージを承認する前にコードと証跡を確認し、変更後は影響を受ける証跡を更新してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールが、作業の内容を左右します。このワークショップでは、instructions を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP server を設定しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズの変化に合わせて調整してください。instructions は標準を設定し、skills は繰り返し可能なタスクを記述し、custom agents は専門的な役割を定義し、MCP server は外部ツールを接続します。agent の要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選択します。構築前にアプローチを検討する場合は **Plan**、集中した変更を進行中に確認する場合は **Interactive**、スコープが明確なタスクには **Autopilot**を使用します。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選択します。

コンテキストは基盤と同じくらい重要です。作成する内容、理由、方法を明確に記述すると、出力は大きく変わります。

## もっと確認すること

中核となるワークフローは完了しました。確認する価値がある CLI 機能をいくつか紹介します。

- `/review`: code review agent に変更の分析を依頼します。
- `/rubber-duck`: 問題について話し合い、別の視点を得ます。
- `/fleet`: 独立したサブタスクを並列で調整します。
- `/worktree`: 別のタスクを隔離します。
- `/delegate`: タスクを Copilot cloud agent に送信します。

## 次のステップ

ツールを使いこなせるようになる最善の方法は、使い続けることです。本番コード、趣味のコード、何年も頭に浮かんでいても作り始められなかった小さなアプリに使用してください。学びをチームと共有し、チームから学びましょう。いつものように、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。ほかの環境と比較する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLIをカスタマイズする][customize-cli]
- [Copilot CLIで pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
