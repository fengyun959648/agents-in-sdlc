---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善や機能追加に関する複数のタスクを GitHub Copilot と進めてきました。コードにドキュメントを追加し、デザイン チームが改善できる関連ゲーム機能を構築し、高コントラストとライト モードの切り替えを含むアクセシビリティ機能を実装するよう依頼しました。変更を確認し、必要に応じて Copilot にフィードバックを伝え、作業を改善しましょう。

### シナリオ

これまで何度も確認したように、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスを進める必要があります。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に対する GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ監視なしでタスクを実行するため、安全性を確保する制約が設けられています。

- Copilot はリポジトリへの読み取りアクセスを持ち、コード変更に使うブランチに限って書き込みアクセスを持ちます。
- Cloud agent は GitHub Actions 内の独立した一時的な環境で動作します。
- GitHub Actions workflow を実行するには、人間による承認が必要です。
- MCP サーバーを含む外部リソースへの[アクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、コードにドキュメントを追加するために GitHub Copilot cloud agent が作成した最初のプルリクエスト (PR) を、GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR の確認中に、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。既定で外部リソース（外部 MCP サーバーへの呼び出しを含む）へのアクセスは制限されるため、これは想定どおりです。必要に応じて、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、PR の一覧を開きます。
3. **Add missing documentation** など、ドキュメントを追加する PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は Copilot が作業を完了するまで待ちます。数分かかることがあるため、休憩したり、学んだことを振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選択して変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc doc comment など、更新されたコードやドキュメントを確認します。変更内容は実行ごとに異なります。

    レビュー中は、演習 2 の冒頭で確認した instruction file に由来する TSDoc doc comment、TypeScript の規約、コメント ヘッダーを確認します。

6. 変更をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示があることを確認します。
8. workflow の承認待ちがある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄に workflow が追加されます。単一 Astro アプリのプロジェクト チェックがすべて成功するまで、数分かかることがあります。

## GitHub Copilot に変更を依頼する

PR での Copilot との作業は一方通行ではありません。チーム メンバーと同じように、PR のコメントやコードへのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するための新しいセッションを開始します。結果は確定的ではないため、依頼内容を固定することはできません。次のような変更を依頼できます。

- 各コード ファイルの先頭に、ファイルの役割を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上記の案またはコードベースに必要な別の案を使い、**@copilot** にメンションして、生成されたドキュメントへの変更を依頼するコメントを追加します。
2. **View Session** を選択して Copilot の作業を確認します。更新のため、新しいセッションが開始されます。
3. **Back to pull request** を選択して PR に戻れます。

    ![プルリクエストに戻るボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して変更をレビューします。

納得できるまで反復して改善してください。完了したら、PR をドラフトからレビュー可能な状態に変更して、`main` ブランチにマージできます。

![PR をレビュー可能な状態に変更する画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、関連ゲーム機能を示す PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 変更をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. workflow の承認待ちを示す表示があることを確認します。
7. workflow の承認待ちがある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄に workflow が追加されます。単一 Astro アプリのプロジェクト チェックがすべて成功するまで、数分かかることがあります。
9. **省略可能:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動で試すこともできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えて次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を構築しました。前と同じように Copilot cloud agent にコメントを追加して更新を依頼できます。たとえば、表示する関連ゲームの数の調整や、コメント ヘッダーと TSDoc doc comment の追加を依頼できます（この Issue はカスタム命令を更新する**前**に割り当てました）。**Conversation** タブにコメントを追加すると、Copilot が新しいセッションで対応します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントが実装した機能をレビューします。この PR には、演習 3 で割り当てた高コントラスト モードと、演習 4 で mission control から依頼したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、高コントラスト モードを示す PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は Copilot が作業を完了するまで待ちます。数分かかることがあります。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 特に次の点に注意して実装を確認します。
   - モードを切り替える UI component。
   - ユーザー設定を保存する local storage の利用。
   - 高コントラスト モードとライト モードの CSS またはスタイルの変更。
   - アクセシビリティ属性（ARIA label、キーボード操作など）。
   - モードの切り替えを管理する JavaScript/TypeScript コード。

6. 変更をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示があることを確認します。
8. workflow の承認待ちがある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄に workflow が追加されます。単一 Astro アプリのプロジェクト チェックがすべて成功するまで、数分かかることがあります。
10. **省略可能:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動で試すことができます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名に置き換えて次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリを起動し、ブラウザーで高コントラストとライト モードを切り替えて、再読み込み後も設定が保持されることを確認します。

アクセシビリティ カスタム エージェントが、アクセシビリティのベスト プラクティスに沿って機能を実装するよう Copilot を導いたことが分かります。アクセシビリティに関する懸念や改善点があれば、前の PR と同じようにコメントで **@copilot** に更新を依頼できます。

## 省略可能な演習 — 委任を続ける

Cloud agent に実際のバックログ項目を任せ、その間に別の作業に集中する方法を試しましょう。リポジトリにいくつか Issue を作成して Copilot に割り当てます。たとえば次のような内容です。

- ゲーム詳細ページに支援者向け問い合わせフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンでは、次のことを行いました。

- **このリポジトリのカスタム instruction file を確認し**、cloud agent の出力に与える影響を確認しました。
- **Issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- **アクセシビリティ用のカスタム エージェントを作成して使い**、高コントラストとライト モードの切り替えを追加しました。
- **Copilot agents ページを mission control として使い**、実行中のアクセシビリティ セッションを監視して方向づけました。
- **cloud agent のプルリクエストをレビューして反復改善し**、`@copilot` に変更を依頼して workflow を承認しました。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。ほかの環境のハーネスでは、ここで学んだ内容を発展させられます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から離れずに Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、agent skill、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agent に戻る省略可能な `/delegate` bridge を使って、ターミナルから 2 つの変更をレビューしてリリースします。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテスト カバレッジの Issue を cloud agent に割り当てます。
- 別の領域向けにカスタム エージェントを作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow に関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
