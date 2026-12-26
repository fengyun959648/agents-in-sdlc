---
title: "演習 2 - Copilot Agent Mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな変更でも、通常は複数のファイルを更新し、テストを実行するなどの作業が必要です。開発者は、必要なファイルを探して変更し、テストを実行し、問題をデバッグし、変更漏れのファイルを見つけてさらに修正するという流れで作業します。作業は続きます。

こうした作業には Copilot Agent Mode が役立ちます。

Copilot Agent Mode は IDE 内でより自律的に動作します。既存のプロジェクト構造を調べ、必要な変更を加え、テストなどのタスクを実行し、見つかった問題を自動で修正します。Agent Mode を使って Web サイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。Agent mode は IDE 内でタスクを実行し、すばやいフィードバックと対話を可能にします。Cloud agent はチーム メンバーのように非同期で作業し、Issue とプルリクエストを介してやり取りします。

この演習では、次の方法を学びます。

- Copilot Agent Mode でプロジェクトを調べ、関連ファイルを特定して、連携する変更を加える。
- GitHub Copilot Agent Mode で UI とデータ レイヤーにまたがる機能を実装する。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリと発行元で絞り込めるようにします。前の演習で publishers helper を追加しました。Copilot Agent Mode を使って、データ レイヤー、UI、テストの残りの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを確認して現在の機能を理解します。

この Web サイトは、開発者向けテーマのボードゲームを扱うクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページは frontmatter 内で Drizzle ORM を使い、ローカルの SQLite データベースに直接クエリします。別のバックエンド API やクライアント側 UI framework はありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、インタラクティブな処理には標準 DOM API を使う小規模で範囲を限定した Astro `<script>` を使います。

### Web サイトを起動する

Web サイトを簡単に実行できるよう、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。次の手順で GitHub Codespace 内から実行します。

1. Codespace に戻ります。前の演習を終えて `main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内で新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` をブラウザーで開くかどうかを確認するダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace で localhost URL のリンクを選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Web サーバーを実行している Codespace への非公開 tunnel です。

### Web サイトを確認する

Web サイトが実行されたら、機能を確認します。主な機能は次のとおりです。

- **ホームページ**: ボードゲームの一覧とタイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなど、ゲームの詳細が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。該当する手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して強化しましょう。まず、バックログを確認します。テンプレートからプロジェクトを作成したときに Issue のバックログも自動で作成されています。GitHub Copilot に一覧を表示してもらいます。

1. Chat ビューのエージェント一覧から **Agent** を選択します。**Agent** はファイルをまたいで自律的に計画と実装を行い、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント一覧](../../../_images/shared-chat-mode-selector.png)

2. 利用できるモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定のモデルを推奨していません。教材の作成には Claude Sonnet 4.5 を使用したため、手順にも記載しています。提案に一貫性を持たせ、学習を進めやすくすることが目的です。ただし LLM は確率的に動作するため、ワークショップの例とは異なる提案が表示されることがあります。これは想定どおりです。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使う場合がありますが、同じタスクを完了できるはずです。

3. 次のプロンプトを Copilot に送信して、Issue のバックログについて質問します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーにとって有用だと判断した順に、項目を優先順位付けしたことが分かります。

## Instruction file を確認する

Copilot にコードを生成させる前に、作業に必要なコンテキストを提供する instruction file を確認します。Web サイトへの機能追加の方法を説明する [user interface (UI) instruction][ui-instructions] を使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関する全般的なガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要。
   - component の設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、ファイル種別ごとの instruction file へのリンク。

> [!TIP]
> Instruction file から、ほかの instruction file やプロジェクト内のファイルを参照できます。パスは instruction file からの相対パスです。これにより再利用しやすくなり、複雑な命令を小さな単位に分割し、例やテンプレートを示せます。

## フィルタリング機能を実装する

フィルタリングの完成には、少なくとも 3 つの更新が必要です。

- データ レイヤー (`src/lib/`) のフィルタリング ロジックを追加または調整する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

さらに、コードベースにマージする前にテストを実行して成功させる必要があります。Copilot Agent Mode にこれらを依頼できます。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、instruction file を追加します。

   ![UI instruction file の選択例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント一覧で **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント一覧](../../../_images/shared-chat-mode-selector.png)

4. モデルが引き続き **Claude Sonnet 4.5** に設定されていることを確認します。
5. バックログにある関連 Issue に基づいて機能を実装するよう、次のプロンプトを使って Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイル（データ レイヤー helper、UI、テスト）を見つけて変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調査する様子](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行います。タスクとコードベースの複雑さによっては数分かかる場合があります。作業中にコード エディターに **Keep** と **Undo** が表示されることがあります。完了時にはすべての変更に **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![テストの実行を確認する Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理の途中で一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はエラーがなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を試します。
11. 動作を確認し、コードをレビューしたら Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys の Web サイトに機能を追加しました。次のことを学びました。

- GitHub Copilot Agent Mode で UI とデータ レイヤーにまたがる機能を実装する。
- Copilot Agent Mode でプロジェクトを調べ、関連ファイルを特定して連携する変更を加える。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする。

次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲーム一覧が増えたらページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションの実装を依頼してみましょう。次の点を検討してください。

- 既存の instruction file を使うなど、既存のベスト プラクティスに従う。
- ユーザーがページ サイズを選択できるようにするか、固定値にするかを決める。
- 希望する実装に必要なガイダンスをプロンプトで Copilot に伝える。
- Copilot に変更を依頼し、コンテキストを伝えながら反復する。これは Copilot と作業する通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: 役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
