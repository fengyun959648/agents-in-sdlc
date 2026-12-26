---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段のコード エディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で Copilot Chat の agent mode を操作し、MCP で外部ツールに接続して、カスタム エージェントを活用できます。IDE を離れずに作業でき、Copilot はファイル、ターミナル、問題をすべて確認できます。

まずカスタム指示を追加し、Copilot がそれに従うことを確認します。次に、agent mode で UI、データ レイヤー、テストにまたがるフィルタリング機能を構築します。Playwright MCP サーバーに接続し、プルリクエストを開く前に Copilot にブラウザーで機能をテストさせます。最後に、アクセシビリティ作業用のカスタム エージェントをレビューして使い、エディターを離れずに Copilot の変更を監視し、方向づけて反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | VS Code でカスタム指示を追加して検証します |
| [2. Agent Mode][ex2] | コード生成 | Agent mode でフィルタリング機能を構築します |
| [3. Playwright による MCP][ex3] | 外部ツール | Playwright MCP サーバーでブラウザーから機能をテストします |
| [4. カスタム エージェント][ex4] | 専門エージェント | カスタム エージェントをレビューして使います |
| [5. エージェントの管理][ex5] | 監視 | エージェント セッションを監視して方向づけます |
| [6. 反復][ex6] | レビュー | Copilot の作業をローカルでレビューし、次のステップを選びます |
| [オプション: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit を使う 3 つのモジュールでモデルを準備し、エージェントをデプロイしてサイトに接続します |

## 前提条件

このワークショップを始める前に、次のものを用意してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランをお持ちでない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、コードレビュー、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

[callout-student-plan-education]: https://github.com/education/students

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
