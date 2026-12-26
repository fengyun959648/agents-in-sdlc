---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent mode でフィルタリング機能を構築しました。プルリクエストを開く前に、ブラウザーで実際に動くことを確認します。自分でアプリを操作する代わりに、**Playwright MCP server** に接続し、Copilot に実際のブラウザーを操作させて機能をテストし、その後ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する方法を学びます。
- workspace に Playwright MCP サーバーを追加します。
- Copilot にブラウザーでフィルタリング機能を手動テストさせます。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

Agent mode は、エディターの外部にアクセスできると、さらに強力になります。Model Context Protocol (MCP) は Copilot がこれを実現するための標準であり、エージェントが外部のツールやサービスと通信できます。

![Agent mode の内部構造と、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとのやり取りを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信する方法を提供します。MCP を使うと、AI エージェントは resource を通じて最新情報にアクセスし、tool を通じてユーザーに代わって操作できます。

ツールとリソースには MCP サーバーを介してアクセスします。MCP サーバーは、AI エージェントと外部のツールやサービス（既存 API や NPM package などのローカル ツール）の間の通信を管理します。それぞれのサーバーは、エージェントが利用できるツールとリソースのセットを提供します。

よく使われる MCP サーバーには、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。リポジトリの作成と更新、Issue やプルリクエストの管理などをエージェントが実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化を提供します。Web ページの移動、フォーム入力、ボタンの選択などをエージェントが実行できます。

ほかにも、さまざまなツールやリソースを提供する MCP サーバーがあります。GitHub はエコシステム内の MCP を見つけやすくし、貢献を促進するため、[MCP registry](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティの面では、MCP サーバーをプロジェクトのほかの依存関係と同じように扱ってください。利用前にソースコードを慎重にレビューし、公開元を確認し、セキュリティへの影響を検討します。信頼できる MCP サーバーだけを使い、機密リソースや操作へのアクセス許可には注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code workspace から利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` 設定はプロジェクト テンプレートに含まれているため、前の演習で Copilot がバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルにインストールする必要はありません。VS Code が HTTP 経由で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと Copilot がブラウザーを操作できます。これは機能をテストするために必要です。

1. `.vscode/mcp.json` で `github` の隣に `playwright` を追加し、ファイルが次のようになるようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル** サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag を付けると、画面に表示しないブラウザーを実行します。デスクトップ画面がない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトでは end-to-end test に Playwright を使うため、必要なブラウザーはすでにインストールされていることが多いです。Copilot がブラウザーの不足を報告した場合は、`npx playwright install chromium` を実行させてから再試行します。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。Copilot がサーバーのツールを初めて必要としたときに VS Code が起動し、サーバーを信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` 設定の上に **Start** 操作が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Code からサーバーを信頼するか確認されたら、設定をレビューして信頼を選び、サーバーを起動します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot が初めてツールを使うときに、VS Code がサーバーを起動して信頼を求めます。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを確認する代わりに、エージェントがページを開いて移動し、フィルターを適用して結果を読み上げ、観察した内容を要約します。会話を離れずに機能が期待どおりに動作するか確認できます。

内部では、Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を参照します。エージェントは、支援技術と同様に、button、link、list item などのラベル付き要素を使って判断します。簡単な機能確認を、アクセシビリティの基本的な確認にも活用できます。

サーバーを接続してアプリを起動した状態で、次の prompt を Copilot に送信し、フィルタリングをテストします。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを通じてブラウザーを起動し、各手順を実行して結果を報告します。Issue にある受け入れ条件に照らして要約を読みます。問題があれば、プルリクエストを開く前に追加の質問をしたり、コードの修正を依頼したりします。

> [!NOTE]
> このテストを実行するには、アプリが `http://localhost:4321` で動作している必要があります。開発サーバーを停止した場合は、prompt を送信する前に再起動します。Playwright MCP サーバーを初めて使用するときは、Copilot がブラウザーをダウンロードする場合があります。ブラウザーがないという報告があれば、`npx playwright install chromium` を実行させて再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したので、チームがレビューできるようプルリクエスト (PR) を開きます。まず `filtering-vscode` ブランチを公開します。

1. Codespace で **Source Control** パネルに移動し、Copilot の変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使ってコミット メッセージを生成します。

   ![変更内容が表示された Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub command-line interface (CLI) など、PR を作成する方法はいくつかあります。GitHub Copilot を利用しているので、Copilot に PR を作成してもらいましょう。関連する Issue を見つけて PR に関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. Copilot が GitHub ツールを使えるよう、エージェント一覧で **Agent** を選択します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot が情報を集めて操作を実行できるようにします。GitHub ツールを初めて使うときは、GitHub での認証を求められる場合があります。指示に従って許可してください。
5. Copilot が Issue を検索して該当するものを見つけ、PR を作成したことを確認します。
6. Copilot が生成したリンクを選択して PR をレビューします。ただし、**まだマージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する方法を学びました。
- workspace に Playwright MCP サーバーを追加しました。
- Copilot にブラウザーでフィルタリング機能を手動テストさせました。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成しました。

MCP サーバーを使って機能を**テスト**しましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は[カスタム エージェント][next-lesson]を作成し、アクセシビリティ レビューのような作業に活用します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
