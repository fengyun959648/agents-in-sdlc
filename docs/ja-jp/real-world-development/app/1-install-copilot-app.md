---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップ アプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。すべての作業を自分で行うのではなく、それぞれ独立したワークスペースにいる複数のエージェントに並行して指示し、繰り返し作業を自動化するワークフロー向けに設計されています。Node.js のインストールとプロジェクトの準備ができたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートで用意されたバックログを含め、ワークスペースを確認します。
- クイックチャットを試して、アプリについて質問します。

## シナリオ

チームは増え続けるバックログに対応するため、AI エージェントを導入しています。Copilot app では、Issue を選び、エージェントを実行し、変更をレビューしてプルリクエストをマージする作業を一か所から指示できます。このレッスンでは、アプリをインストールして接続し、プロジェクトについての会話を始めます。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、またはいずれかの有料プラン (Pro、Pro+、Business、Enterprise) を利用できます。Copilot Business または Copilot Enterprise では、管理者が **GitHub Copilot app** ポリシーを有効にしている必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずアプリをインストールします。Windows、macOS、Linux 向けのバージョンがあります。アプリをインストールして認証し、Tailspin Toys のリポジトリを追加します。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用中のプラットフォーム向けアプリをダウンロードし、ランディング ページの手順に従ってインストールします。
3. インストール後にアプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com のアカウントでサインインします。データ所在地対応の GitHub Enterprise Cloud を使う場合は **GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、まずクラウド アカウントでオンボーディングを完了します。その後 **Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従い、ブラウザーでアプリを承認します。

5. オンボーディング中にリポジトリを選択する画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選びます。選択を省略して、オンボーディング後に追加することもできます。
6. テーマを選択してオンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリがあるか確認します。すでに一覧に表示されている場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選びます。前提条件のレッスンで記録した owner と repository name を使います。
9. リポジトリがサイドバーに表示されることを確認します。ここで使用するレイアウトでは、`tailspin-toys` などのリポジトリ フォルダーが **Sessions** の下にまとめられ、その下に個々のセッションが表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、アプリの使い方を確認しましょう。サイドバーには、主に次の領域があります。

- **New** — Copilot との新しいチャット セッションを開始します。
- **Pull requests** — アプリの GitHub ネイティブ統合でプルリクエストを表示します。アプリを離れずに一覧表示や絞り込み、CI 状態の確認、レビューができます。
- **Issues** — Issue の一覧表示や絞り込み、Issue からのセッション開始を行います。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済みエージェント タスクです。To-do リストや定期的なプロジェクト保守など、手間のかかる作業を任せるのに便利です。振り返りでは次のステップとして紹介し、追加の演習にはしません。
- **Customize** — MCP サーバー、プラグイン、skill などの component を追加して Copilot app の機能を拡張します。Playwright MCP の設定で使います。
- **Chats** — ブランチや独自のワークスペースを必要としない、質問やブレインストーミング向けの簡易会話です。最初のチャットを開始すると表示されます。表示されない場合は **Sessions** の横にある **+** を選んでチャットを開始します。
- **Sessions** — リポジトリ フォルダーとエージェント セッションをまとめます。`tailspin-toys` などのリポジトリ名を選ぶとリポジトリ ビューが開き、その下のセッションを選ぶと会話に戻れます。各セッションは独立したワークスペースで実行されるため、変更を競合させずに複数のセッションを同時に実行できます。星評価を追加するレッスンで、最初のセッションを開始します。

ワークショップを進めながら、ワークスペースを使っていきましょう。

> [!TIP]
> 迷ったときは Copilot に質問してください。操作方法が分からない場合や、何かが可能かどうか知りたい場合に、Copilot が案内してくれます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどありません。Tailspin Toys も同じです。テンプレートからリポジトリを作成したときに用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で Tailspin Toys のリポジトリ フォルダーを選びます。リポジトリの下にある個別のセッションではなく、フォルダーを選択してください。次に、リポジトリ上部のナビゲーションで **Issues** を選択します。
2. Issue 番号を決めつけず、次のタイトルを探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選択して詳細を読みます。各 Issue からエージェント セッションを開始できます。最初の変更を終えた後、フィルタリングの Issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧は自動的に絞り込まれ、Copilot app に追加したリポジトリの項目だけが表示されます。ほかのリポジトリの作業項目を表示するには、そのリポジトリをアプリに追加します。

## クイックチャットを試す

アプリに慣れるため、アプリ自体について質問してみましょう。**quick chat** はブランチや worktree を作らずに質問やブレインストーミングができるため、セッションを必要としない、その場限りの質問に適しています。

1. サイドバーで **Chats** の横にある **+** を選び、新しいチャットを開きます。**Chats** がまだ表示されていない場合は **Sessions** の横にある **+** を選んで最初のチャットを始めます。開始後に **Chats** が表示されます。
2. アプリ自身のセッションの動作について、次の質問をします。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションが独立した git worktree で実行されるため、変更を競合させずに複数のエージェントを並行して実行できることが分かります。会話は続けても、新しいチャットを始めてもかまいません。

## まとめと次のステップ

GitHub Copilot app をインストールしてプロジェクトを接続し、ワークスペースを確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- ワークスペースを確認し、**Issues** で用意されたバックログを見つける。
- クイックチャットで、その場限りの質問をする。

次は、最初のエージェント セッションを[開始し][next-lesson]、ゲームカードに星評価を表示する変更を加えます。

## リソース

- [GitHub Copilot app でのエージェント セッションの操作][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
