---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加の学習リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備して Copilot CLI をインストールし、プロジェクトを確認して登録済みのフィルタリング Issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果をレビューして、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリングの Issue から始め、Plan モードで進め方を決め、Autopilot モードで構築し、Interactive モードでレビューしました。
- カスタム instruction でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを試しました。
- quality assurance (QA) のカスタム エージェントを作成して選択し、要件、カバレッジ、skill の結果、ブラウザーで確認した証拠を評価しました。
- フィルタリングの変更全体をレビューし、フィルタリング PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使う slash command を確認しました。

## リリースした内容

このワークショップでは、更新済みの `main` から作成した別々のブランチで、2 つの PR を作成します。

1. **星評価:** 既存の `starRating` と、未評価の場合の明示的な表示をゲームカードに追加します。
2. **フィルタリングと品質のワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルタリングの計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、その作業を 1 つの PR にまとめました。

## さまざまな方法で検証する

自動テスト、自分で行うブラウザー確認、MCP を使った Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` skill は unit test、lint、型チェックを実行し、新しい形式で報告しました。QA では、PR の前に要件とテスト カバレッジのレビューと合わせてその結果を確認しました。

追加するテストは、実際に不足している部分を補う必要があります。QA 実行の結果、新たなテストが不要と判断される場合もあります。マージを許可する前に、コードと検証の証拠を確認し、変更後は関連する証拠も更新してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールは、生成される内容に影響します。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA プロファイルを作成して、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。instruction は標準を設定し、skill は繰り返し行うタスクを記述し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて **モードとモデル**を選択します。構築前に進め方を検討するには **Plan**、範囲を絞った変更を確認しながら進めるには **Interactive**、明確に範囲を定めたタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同様に、コンテキストも重要です。何を、なぜ、どのように構築したいかを明確に伝えると、結果が大きく変わります。

## さらに試す

中心的なワークフローを学びました。Copilot CLI には、ほかにも試せる機能があります。

- `/review` で code review agent に変更の分析を依頼します。
- `/rubber-duck` で問題を整理し、別の視点から意見を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

ツールを上達させるには、実際に使い続けることが大切です。本番コード、趣味のコード、長い間作りたいと思っていた小さなアプリなどで試してください。学んだことをチームと共有し、お互いの経験から学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境を比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
