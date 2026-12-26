---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリケーションです。エージェント主導の開発を、1 つの作業に集中できるワークスペースで実現します。並列エージェント セッション、切り替え可能なセッション モード、共有 Canvas、GitHub Issue とプルリクエストのネイティブな管理機能を備えています。さらに **Agent Merge** を使うと、リベース、レビュー フィードバック、継続的インテグレーション (CI) の修正、マージまで、プルリクエストの処理を進められます。

このワークショップでは、Tailspin Toys の一連のワークフローに取り組みます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと事前に用意されたバックログを確認します。
2. 星評価の小さな変更を加え、ブラウザーでレビューして、最初のプルリクエスト (PR) を手動でマージします。
3. フィルタリングの Issue から始め、**Plan** モードで方法を決め、**Autopilot** モードで実装し、**Interactive** モードでレビューします。
4. リポジトリの instruction を更新し、フィルタリング作業に適用します。
5. 既存の `quality-checks` skill をカスタマイズし、プロジェクトのチェックに使います。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. quality assurance (QA) カスタム エージェントを作成して使い、要件、カバレッジ、検証の証拠をレビューします。
8. フィルタリングの変更全体をレビューし、2 つ目の PR に Agent Merge を使います。
9. Canvas の利用可否を確認し、Database Explorer を使った後、リポジトリに保存するトリアージ Canvas を作成してテストします。必要な機能が利用できない場合は、ブロッカーを記録して読み取り専用の方法を使うか、まとめに進みます。

ワークショップの焦点を絞るため、作成する PR は 2 つです。1 つ目は星評価、2 つ目はフィルタリングと instruction、skill、QA プロファイル、テストの更新です。それぞれ更新済みの `main` から開始します。フィルタリングと品質のワークフローでは、1 つのセッション、worktree、ブランチを共有するため、各ツールを学びながら作業を積み重ねられます。最後の Canvas 演習は同じセッションに残し、PR ワークフローを繰り返すのではなく、共有する作業領域の作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成します |
| [1. Copilot app のインストール][ex1] | セットアップ | アプリをインストールし、プロジェクトを接続して、ワークスペースを確認します |
| [2. 星評価を追加する: 小さく始める][ex2] | 最初の変更 | 既存の評価と未評価の場合の表示を追加し、最初の PR をマージします |
| [3. Agent mode: Plan と Autopilot][ex3] | Agent mode | Issue から機能を計画し、Autopilot で実装して Interactive モードでレビューします |
| [4. カスタム命令で Copilot を導く][ex4] | コンテキスト | instruction を確認して更新し、フィルタリングに適用します |
| [5. quality-checks skill をカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存 skill を確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize で MCP を構成し、フィルタリングの動作を確認します |
| [7. QA エージェントを作成して使う][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、最終的な検証の証拠を集めます |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | フィルタリング、instruction、skill、QA プロファイル、テストを確認し、2 つ目の PR に Agent Merge を使います |
| [9. Canvas を確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに保存するトリアージ Canvas を作成してテストします |
| [10. 振り返りと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加のリソースを確認します |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランがある GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかを実行するコンピューター
- [ ] コンピューターに[インストールされた Git][install-git]

> [!TIP]
> 有料プランをお持ちでない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、コードレビュー、Copilot CLI の機能が含まれるため、すべてのハーネスを完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで実行されます。[前提条件のレッスン][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者が **GitHub Copilot app** ポリシーを有効にしている必要があります。これは Copilot CLI のポリシーとは別です。

## はじめに

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
