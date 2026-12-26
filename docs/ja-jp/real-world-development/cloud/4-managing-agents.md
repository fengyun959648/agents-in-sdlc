---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前のいくつかの演習では、ユーザー エクスペリエンスの改善や機能追加に関する 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

GitHub.com の[agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがいくつかあります。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに指示を追加して作業を導いたりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに指示を追加し、機能を依頼します。

## シナリオ

高コントラスト モードの作成をエージェントに割り当てた後、チームはライト モードも追加することにしました。サイトのスタイルを更新し、切り替え機能も追加する作業がすでに進んでいるため、ライト モードも含めるのが自然です。高コントラストに加えてライト モードも追加するよう、エージェントの作業を方向づけます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左側のペインにあるタスク一覧を確認します。割り当てた次のタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトに高コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実行した操作を確認します。たとえば、次のものがあります。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するためのさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況と採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここから PR と変更されたファイルを表示し、進捗を監視できます。

## cloud agent に追加の指示を出す

実行中のタスクを確認したので、高コントラスト モードの作業中にライト モードも追加するよう Copilot に依頼します。

1. 高コントラスト モードを追加するセッションを選択します。正確なタイトルは、Copilot が付けた名前や作業状況によって異なります。

    ![Mission control にあるアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことが分かるまで、数分間セッションを確認します。作業が始まると、以下の例のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページで、Copilot の作業中にアクティブ セッションへ指示を追加するダイアログが表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加することを確認します。

## Copilot に作業を続けさせる

前と同じように、Copilot は更新されたタスクに取りかかります。メッセージを送信した時点で実行中だった手順が完了した後、新しい依頼が作業の流れに反映されます。

前と同様に、完了まで数分かかることがあります。その間に、これまで学んだ内容を振り返りましょう。

## まとめと次のステップ

GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である Copilot agents ページを確認しました。この mission control では、進行中および完了済みのタスクを追跡し、作業をレビューし、実行中のタスクに追加の指示を送って範囲を調整できます。

このレッスンでは、次のことを行いました。

- mission control と agents ページで cloud agent のタスクを監視しました。
- 実行中のセッションに追加の機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成したプルリクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
