---
title: "レッスン 3 - エージェント モード: Issue から始める"
description: "GitHub Copilot app の Plan モードと Autopilot モードを使って、より大きな機能を構築します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

前のレッスンでは、GitHub Copilot app を使って最初の変更を行いました。ここでは、より大きな機能に取り組みます。プレイヤーがカテゴリや発行元でゲームを絞り込めるようにします。最初の変更では、Copilot に単一の機能を依頼しました。今回は、より大きく、複数の変更が必要な機能に取り組みます。Plan モードで実装前に要件を話し合い、Autopilot モードで作業を進めます。

このレッスンでは、次のことを行います。

- GitHub Issue からセッションを開始します。
- Plan モードでエージェントとソリューションを話し合います。
- Autopilot モードを使って機能を実装し、必要に応じて作業に介入します。
- Copilot と変更内容をレビューし、マージします。

## シナリオ

Tailspin Toys のホームページにはゲームの一覧が表示されます。プレイヤーから、カテゴリや発行元でゲームを絞り込めるようにしてほしいという要望があります。これは、最初に追加した星評価よりも大きな機能です。ゲームカードを表示するだけでなく、新しいカテゴリ フィルター UI、発行元フィルター、選択したオプションを適用するサーバーサイド ロジックが必要です。

> [!NOTE]
> 前のレッスンでゲーム評価を PR 1 としてマージしたため、このレッスンで作成する PR は PR 2 になります。PR 番号が同じでなくても問題ありません。PR の履歴は利用者ごとに異なります。

## Issue からセッションを開始する

GitHub Copilot app からセッションを開始して、機能のビルドを始めます。

1. GitHub Copilot app を開き、Tailspin Toys のリポジトリで **Issues** に移動します。
2. タイトルが **Allow users to filter games by category and publisher** の Issue を探します。番号を決めつけず、Issue がない場合は、前提条件の演習を完了しているか確認してください。
3. Issue を開き、内容を読みます。
4. **Start session** を選択します。

このセッションは Issue にリンクされるため、作業がどのリクエストに関連しているかが明確になります。

## Plan モードで実装方法を相談する

Plan モードでは、エージェントに調査や計画の作成をさせ、実装の前にその計画を確認できます。

1. プロンプト ボックスの下で **Plan** モードを選びます。
2. 実装を始める前に機能を調査して計画を立てるよう、Copilot に依頼します。

    ```plaintext
    Look at the current codebase. Create a plan for adding a category filter and a publisher filter to the games list. Both filters should work together. Don't implement yet. Ask me questions about anything unclear.
    ```

3. Copilot がコードベースを調査し、計画の下書きを提示します。
4. 一度にすべてを扱うのではなく、機能をいくつかの作業に分けるよう依頼します。
5. 計画を確認して改善します。UX を検討し、絞り込みとページネーションを一緒に使えるかを確認し、見落としを加えます。

Plan モードでは、Copilot とやり取りしながら計画を変更できます。詳細が明らかになったら質問し、要件を調整してください。計画に問題がなければ **Start implementation** を選びます。

## Autopilot モードで機能を実装する

Plan モードで計画を確認したら、Autopilot モードに切り替えます。Autopilot では、Copilot が作業を進めながら、次の一手についてユーザーの承認を求めるのではなく、実装の判断を自律的に行います。Copilot がコードを変更し、問題があれば自ら解決して、機能を完成させようとします。

1. **Start implementation** を選択して、計画を Autopilot に渡します。
2. Copilot が機能を実装し、自動チェックを実行します。完了まで待ちます。
3. 定期的に進行状況を確認します。想定外の進め方を見つけたら、プロンプトを送って軌道を修正します。
4. すべてのチェックが完了したら、Copilot にブラウザー Canvas で機能を確認してもらいます。
5. フィルターとページネーションが期待どおりに動作することを確認します。

> [!TIP]
> 複雑な機能に取り組むときは、Copilot が効果的に作業しているか定期的に確認してください。作業が止まっているように見える場合や、想定外の結果になりそうな場合は、エージェントを誘導するためにプロンプトを送ります。何かを実行またはインストールしようとした場合は、その内容を確認してから承認してください。

## 変更をレビューする

機能ができたら、PR を作成する前に変更をレビューします。

1. 変更済みファイルを確認します。カテゴリと発行元の両方で絞り込めることを確かめます。
2. エージェントが実行した自動チェックの結果を確認します。数値を使ったページネーションとの相互作用など、関連する動作をテストしていることを確認してください。前提条件が不足していたり、チェックがスキップされていたりする場合は成功とは見なせません。依存関係のインストールが必要なときは、内容を確認してから承認します。
3. ブラウザー Canvas で変更を確認します。UI の見た目を確認し、フィルターを組み合わせて正しい結果が表示されることを確かめます。
4. **Code Review** を選択し、Copilot に会話のコンテキスト、変更されたコード、プロジェクトのコーディング規約を使って、潜在的なバグや問題を調べてもらいます。
5. Copilot の指摘を確認します。正しい場合は修正を依頼し、誤っている場合はその理由を説明します。
6. 変更に満足したら PR を作成します。
7. PR の提案内容を確認します。PR の概要は、作業中に回答した内容を踏まえて自動生成されています。問題がなければ **Create** を選択します。

PR は `main` ブランチに直接マージされず、別のブランチに作成されます。リポジトリが Issue のリンクを必須としている場合、PR には作業を開始した Issue が関連付けられます。CI が実行され、利用可能な場合はプレビュー環境が作成されます。

> [!TIP]
> PR の詳細やコードのレビューは GitHub Copilot app 内で行えます。PR ページの表示には「閉じて」GitHub.com に移動する必要はありません。

## PR をレビューしてマージする

作業は完了しました。PR を確認してマージしましょう。

1. **Pull requests** に移動して PR を確認します。
2. 利用可能な場合は、プレビュー デプロイを開いて変更を試します。
3. Copilot のコード レビューの指摘を確認します。実行したテストの結果も確認してください。
4. レビューに問題がなければ、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って、より大きな機能を計画、実装、レビューしました。具体的には次のことを行いました。

- Issue からセッションを開始しました。
- Plan モードで複数ステップの実装計画を作成し、改善しました。
- Autopilot モードを使って、フィルタリング機能の実装とテストを行いました。
- ブラウザー Canvas で変更を確認し、Copilot のコード レビューを使いました。
- PR を作成してマージしました。

次は、[独自のカスタム instructions を追加][next-lesson]して、Copilot の変更をプロジェクトの規約に合わせます。

## リソース

- [GitHub Copilot app でのエージェント セッションの操作][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
