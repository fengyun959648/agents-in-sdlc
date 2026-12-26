---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。特定のコンテキストを Copilot と共有する方法はいくつかあります。重要な方法の 1 つが[Instruction file][instruction-files]です。コード生成のガイダンスを提供できます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる仕組みを確認します。
- 現在の instruction を使い、フィルタリングに必要な最初のデータ スライスとして publishers helper を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトを再実行し、生成されたコードが新しい標準に従うことを確認します。
- instruction の更新とフィルタリングの土台を `main` にコミットし、次の演習で Copilot が更新済みのガイダンスを使えるようにします。

> [!CAUTION]
> 生成されたコードは、設定した標準から外れることがあります。Copilot は非決定的です。この演習の目的は、instruction を更新した後の傾向を確認することであり、出力を 1 文字単位で一致させることではありません。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にする必要があります。
- コードには TSDoc の doc comment でドキュメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使って、これらのプラクティスに沿って作業するために必要な情報を Copilot に渡します。

### Custom instructions

Custom instruction は、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解させるために使います。関連性の高い提案やコード スニペットを得やすくなり、コーディング規約、使用するライブラリ、コードに含めるコメントの種類などを指定できます。命令はリポジトリ全体に適用することも、特定のファイル種別に対するタスク単位のコンテキストとして作成することもできます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に送られる単一の instruction file です。技術スタック、構築しているものの概要、ベスト プラクティスなど、ほとんどの chat や CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語、UI component や unit test の作成などのタスクに関するガイドラインを提供できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat でのコード生成にのみ使用され、コード補完や next-edit suggestion には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と、`applyTo` front matter を持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[ほかの標準に沿った instruction file][custom-instructions-support]もサポートしています。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成方法を詳しく扱うことは、このワークショップの範囲外です。サンプル プロジェクトでは代表的な方法を示しています。

- `copilot-instructions.md` には、構築するものの説明、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、ファイル種別（unit test、Astro component、データ レイヤー）や特定のタスク向けの命令を記載します。
- 自然な言葉を使って明確に説明し、コードの良い例と避けるべき例を示します。

Instruction file の作り方にも AI の使い方にも唯一の正解はありません。試行錯誤し、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file のセットがあると便利です。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に instruction file の生成を手伝ってもらうこともできます。surface ごとに操作は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init`）。利用中の surface のレッスンで、関連する操作を説明します。
>
> テンプレートや出発点を探す場合は、instruction file、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

リポジトリに含まれる instruction file を確認します。中核となる `copilot-instructions.md` と、タスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスにも注目してください。Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データ レイヤー、テストなどの instruction を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、命令を適用するファイルを示す glob（リポジトリのルートからの相対パス）を指定しています。この例では、`**/*.test.ts` などに一致するすべての TypeScript test ファイルが対象です。
5. unit test 作成に特化した命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾まで確認します。ほかの instruction file やプロジェクト内の既存ファイルへのリンクを確認します。大きな instruction セットを再利用可能な単位に分け、Copilot が参考にする例を示せます。（パスはリポジトリのルートではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ベスト プラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## Instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。該当する手順で説明します。

カスタム命令の効果を確認するため、まず現在の instruction file を使ってプロンプトを送信します。その後、ファイルを更新して同じプロンプトを再送信し、違いを確認します。

1. Copilot が必要なコンテキストだけを読み取れるよう、前の演習で開いたエディター タブを閉じます。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に伝えます。
3. Chat ビューのエージェント一覧から **Agent** を選択し、ファイルを変更できるようにします。

   ![Chat ビューのエージェント一覧](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べてコードの変更を適用します。helper とそのテストなど、複数のファイルが変更される場合があります。
6. 提案された helper が、第一引数に `db` client を受け取り、発行元の型付き配列を返す関数になっていることを確認します。これは `.github/instructions/drizzle.instructions.md` にある `src/lib/*.ts` 向けのデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、依頼していなくても doc comment を追加する場合があります。その場合でも問題ありません。instruction 更新後の一貫性が向上することが、この演習の目的です。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` は、Copilot にプロジェクト レベルの情報を提供します。コードの提案を改善できるよう、リポジトリの標準を記録しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近の **Code formatting requirements** セクションを探します。コーディング標準はありますが、コード内ドキュメントのルールはありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、ファイル コメント ヘッダーと TSDoc doc comment を追加するよう指示する次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は全体的なガイダンス向けのリポジトリ レベル（`.github/copilot-instructions.md`）にも、言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。doc comment ルールのようにプロジェクト全体に適用する標準は、リポジトリ レベルのファイルに記載します。

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を再び開き、Copilot に対象ファイルを示します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次の例のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc comment があることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで Copilot に新しいプロジェクト標準を伝え、次の演習で使うコードに適用できました。

## Instruction をコミットしてブランチをプッシュする

Instruction file もほかのリポジトリ ファイルと同様に、ソース管理で管理します。変更をコミットしてリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 次のコマンドで instruction と helper の変更を確認します。

   ```bash
   git status
   ```

3. instruction の更新と helper の土台について Copilot が変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 次のコマンドでブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたので、プルリクエストを作成し、バックログにあるドキュメント標準用の Issue に関連付けます。GitHub ツールがプロジェクトに接続済みのため、Copilot に Issue を見つけ、Issue をクローズする PR を作成してマージするよう依頼できます。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは今回が初めてです。プロジェクト テンプレートでは GitHub のツールがすでに workspace に接続されているため、セットアップは不要です。Copilot が初めてツールを使うとき、VS Code から GitHub へのサインインを求められる場合があります。指示に従って許可してください。後の演習で、この接続（Model Context Protocol）について学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント一覧で **Agent** が選択されていることを確認します。
3. 次のプロンプトで、instruction の更新に関する Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。PR には instruction の更新と、今後のフィルタリング作業に使う publishers helper の土台の両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. GitHub の操作を Copilot に許可するよう求められたら、コマンドを確認して適切な場合は **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージし、ローカルのブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub の操作と shell command の実行を許可するよう求められたら、コマンドを確認して適切な場合は **Allow** を選択します。

これで GitHub Copilot の助けを借りてプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを得る方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の instruction を使ったコード生成 prompt を送信し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じ prompt を再実行し、提案されたコードが新しい標準に従うことを確認しました。
- 次の演習で使えるよう、instruction の更新と helper の土台を `main` にコミットしました。

次は[agent mode][next-lesson]で instruction を適用し、Copilot にコードベース全体へ機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム instruction を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot 用の個人カスタム instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
