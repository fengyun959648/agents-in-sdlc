---
title: "レッスン 7 - QA エージェントを作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動チェックを実行し、Playwright MCP でブラウザーからフィルタリング機能を確認しました。次は、明確に定義した QA プロセスを持つカスタム エージェントに、これらの機能をまとめます。

このレッスンでは、次のことを行います。

- カスタム エージェントが instruction、skill、MCP ツールと連携する仕組みを確認します。
- 再利用可能な quality assurance プロファイルを作成して確認します。
- QA エージェントを選び、フィルタリングの Issue に照らして調査結果をレビューします。

## シナリオ

Tailspin Toys では、プルリクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫して確認する必要があります。カスタム エージェントで QA プロセスを調整し、再利用可能なレポートを作成できます。

## カスタム エージェントとは

カスタム エージェントは、Markdown プロファイルで定義する Copilot の専門的なバージョンです。プロファイルには、エージェントの目的、命令、利用できるツールを記載します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまで使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの instruction はチームの標準を説明します。`quality-checks` skill は繰り返し実行できるチェックをまとめます。Playwright MCP はブラウザー操作のツールを提供します。QA プロファイルは、要件を評価して結果を報告する際に Copilot がこれらの機能をどう使うかを指示します。ほかの設定を置き換えたり、別の会話を開始したりする必要はありません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用可能な QA プロファイルを Copilot に作成してもらいます。プロファイルには、QA が実施するチェックと守るべき境界の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. 既定のエージェントに新しいカスタム エージェントを作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使う前に、意図した QA の手順と境界がプロファイルに反映されていることを確認します。これにより、検証だけを依頼したいときに、エージェントが不完全または範囲の広すぎる変更を行うのを防げます。

1. `/diff` を入力して `.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須です。`name` は省略できますが、指定するとエージェントが分かりやすく表示されます。
3. プロファイルの命令を読み、QA が要件から確認を始め、リポジトリの instruction に従い、`quality-checks` skill を実行し、Playwright MCP を使うことを確認します。
4. QA が根拠を示して報告し、実装コードを変更する前に許可を求め、変更をコミットせずプルリクエストも開かないことを確認します。
5. これらの役割や境界が不足している場合は、続行する前に既定のエージェントに修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話の開始時にプロジェクトのエージェントを読み込みます。プロファイルを作成した後、同じフィルタリングの会話を再開し、QA を選択します。これにより、すでに共有した Issue と計画上の決定を利用できます。

1. 次の prompt でエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりの場合、利用可能なエージェントの一覧に表示されないことがあります。それでも、上記のコマンドで有効にできます。

2. 次の prompt で QA エージェントに機能をレビューするよう依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 作業が終わったら、レポートを確認します。

## まとめと次のステップ

再利用可能な専門的役割をワークフローに追加し、その結果をレビューしました。このレッスンでは、次のことを行いました。

- カスタム エージェントが instruction、skill、MCP ツールと連携する仕組みを確認しました。
- 再利用可能な quality assurance プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルタリングの Issue に照らして調査結果をレビューしました。

実装、skill の更新、QA プロファイル、テスト、検証レポートの準備ができました。次は、これらをまとめて[機能の PR を作成し、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
