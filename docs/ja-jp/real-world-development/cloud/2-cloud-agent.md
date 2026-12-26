---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

技術的負債に悩まされていない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残された機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などの作業を自律的に実行するために作られています。作業が終わると、エージェントは人間の開発者がレビューできるドラフト PR を作成します。これにより、時間のかかる作業を任せ、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次のことを確認します。

- コード生成環境をカスタマイズする。
- 操作を安全に実行する。
- 範囲を明確にした Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のサイトを作成した委託先がドキュメントを十分に整備しなかったため、アプリケーションにほとんどドキュメントがありません。まず、アプリケーションのエクスポート関数すべてに TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。ゲームの詳細ページに同じカテゴリの関連ゲームを表示し、閲覧を続けられるようにします。今すぐ完成度の高い実装にする必要はなく、UX の受け入れテストに使える状態があれば十分です。これは現在のブロッカーですが、ほかに優先度の高い Issue もあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に非同期で作業を任せれば、開発者はほかの作業に集中し、完了後に戻って結果をレビューできます。

## GitHub Copilot cloud agent を知る

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]など、さまざまな方法で作業を依頼できます。割り当てると、Copilot は進捗を追跡するドラフトのプルリクエストを作成し、環境をセットアップしてタスクに取りかかります。進行中または完了後に Copilot のセッションを確認できます。提案された解決策をレビューできる状態になると、プルリクエストで通知されます。

## 範囲を明確にした命令が重要

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな操作にも、詳細を確認すると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習で、カスタム命令と Copilot への影響を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる instruction file を読み取り専用で確認し、後でその影響を確かめられるようにします。

GitHub の Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc doc comment の要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter で、この instruction が `**/*.test.ts` ファイルに適用されることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てるとき、作成された PR に TSDoc doc comment、TypeScript の規約、コメント ヘッダーが含まれることを確認します。これらは instruction file によるものです。後の演習で PR をレビューするときにも説明します。

## Copilot cloud agent の開発環境をセットアップする

誰がコードを書く場合でも、通常は環境とセットアップ script が必要です。タスクを Copilot に割り当てる場合も同じです。Copilot もソフトウェア エンジニアと同様に作業します。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業開始前に実行する特別な setup workflow を `.github/workflows/copilot-setup-steps.yml` に作成すると、開発ツールと依存関係を利用できるよう環境をカスタマイズできます。このラボでは、学習の流れを支えるため、すでに設定されています。単一 Astro アプリ用の Node.js、プロジェクトの依存関係、end-to-end test 用のブラウザー バイナリ、移行と seed 済みの SQLite データベースを使えるようにしています。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub workflow ファイルと同様ですが、次の点が重要です。

- `copilot-setup-steps` という単一の job が含まれます。この job は、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` trigger を使うと、リポジトリの **Actions** タブから手動で workflow を実行できます。Copilot が実行するのを待たずに、workflow が正常に動くかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古いか、ドキュメントが不足しています。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成を得意としているため、cloud agent に依頼するのに適した Issue です。Copilot はバックグラウンドで必要なドキュメントを生成します。後の演習で、その結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Copilot に Issue を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` などです。PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo list を作成します。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで数分かかる場合があります。Copilot は先ほどの workflow を実行して環境を作成し、プロジェクトを分析して、問題に取り組む方法を決めています。

13. todo list と、Copilot が実行するタスクをレビューします。
14. PR のタイムラインを下にスクロールし、Copilot が Issue に取りかかったことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ウィンドウの再読み込みが必要な場合があります。

16. ライブ セッションをスクロールして、Copilot が問題に取り組む様子を確認します。コードの探索や現在の状態の把握、計画を考えて決定するための一時停止、コードの作成などを行います。

完了まで数分かかる場合があります。Copilot cloud agent の主な目的の 1 つは、タスクを非同期で実行し、ほかの作業に集中できるようにすることです。この機能を使い、Copilot cloud agent にもう 1 つタスクを割り当てた後、アプリケーションへの機能追加にも取り組みます。

## ゲーム詳細ページに関連ゲーム セクションを追加する

GitHub Copilot cloud agent を使う利点の 1 つは、作業を分担できることです。デザイン チーム向けの関連ゲーム セクションに時間がかからないとしても、その間に別の作業を進められます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Copilot に Issue を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

すぐに Issue の最初のコメントに 👀 が表示されます。Copilot が作業を始めたことを示しています。

![Copilot が Issue に取りかかっていることを目の絵文字で示すコメント](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取りかかっています。Copilot cloud agent はソフトウェア エンジニアと同様に動作するため、積極的に監視する必要はありません。完了後にレビューすればよいので、ここではカスタム エージェントの作成と利用に進みます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を使うと、Issue を Copilot に割り当て、非同期で作業を依頼できます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに利用できます。

このレッスンでは、次のことを行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に実行する方法を確認しました。
- 範囲を明確にした Issue の重要性を学びました。
- Issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、カスタム エージェントの作成と利用に進みます。[Copilot cloud agent は MCP サーバーも使用できます][cloud-agent-mcp]。また、前のモジュールで確認したカスタム命令も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow に関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
