---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、フィルタリング機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことが開発のすべてではありません。手動でコードの動作を検証し、instruction file を使って標準に沿うようにしました。テストや lint、継続的インテグレーション (CI) のほかの作業はどうでしょうか。

このようなタスクには **agent skill** が適しています。skill を使うと、Copilot に適切な操作方法を理解させることができます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果の形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys では、unit test、lint、型チェックに `quality-checks` skill を使っています。チームは結果を読みやすくするため、レポートを改善したいと考えています。

## Instruction、script、resource

Agent skill には、再利用可能なタスク向けの instruction、実行可能な script、補助的な resource がまとめられており、エージェントが必要に応じて読み込みます。基本は skill 名のフォルダーと、その中にある `SKILL.md` ファイルです。Markdown ファイルには、skill の役割を定義する name と description の frontmatter、概要、呼び出すタイミングのガイダンスが含まれます。フォルダーには、実行時に利用する script やほかの resource をサブフォルダーとして追加できます。

> [!NOTE]
> skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存のコマンドを使うため、`SKILL.md` のみで構成されています。

skill はプロジェクトの `.github/skills` フォルダーに配置してチームで共有および再利用できます。またはユーザーの skill フォルダー `~/.copilot/skills` に置くこともできます。

## skill を確認する

Tailspin Toys のチームが unit test、lint、型チェックに使う `quality-checks` skill を確認します。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。description は Copilot が skill を呼び出すタイミングの判断に役立ちます。
3. 命令を読み、テストと lint の手順をどのように案内しているか確認します。
4. skill に **Results output formatting** セクションがまだないことを確認します。

## 変更前に skill を実行する

Copilot に skill の 3 つのチェックを実行してもらいます。

1. Interactive モードのフィルタリング会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されたレポートを確認します。

## レポートをカスタマイズする

どのチェックを実行したか、成功したか、ツールが実際に何を報告したかが分かるレポートに改善しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更した skill を使ってみましょう。Copilot CLI では、会話を再起動せずに編集した skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと同じプロンプトを入力します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されたレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- unit test、lint、型チェック用の `quality-checks` skill を確認しました。
- 結果の形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更は、フィルタリングの機能 PR に含まれます。次は [Playwright MCP サーバー][next-lesson]を使い、Copilot がサイトを直接操作できるようにします。

## skill の例

次のコミュニティの例は参考資料であり、追加のタスクではありません。

- [Agent Skills の仕様][skill-spec]
- [貢献ワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とエクスポート script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
