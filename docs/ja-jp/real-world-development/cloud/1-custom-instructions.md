---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。[Instruction file][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように進めてほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトを変更前後で比較しません。Copilot cloud agent は GitHub Issue に対して非同期に作業するため、リアルタイムで効果を並べて示すのは困難です。このハーネスの後半で cloud agent が作成したプルリクエストをレビューするときに、instruction file の影響を確認します。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。次のような内容です。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にする必要があります。
- コードには TSDoc の doc comment でドキュメントを追加する必要があります。
- 各ファイルの先頭には、そのファイルの役割を説明するコメント ブロックを追加する必要があります。

Instruction file を使うと、これらのプラクティスに沿ってタスクを実行するために必要な情報を Copilot に渡せます。

### Custom instructions

Custom instruction は、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解させるために使います。これにより、関連性の高い提案やコード スニペットを得やすくなります。好みのコーディング規約、使用するライブラリ、コードに含めるコメントの種類などを指定できます。命令はリポジトリ全体に適用することも、特定のファイル種別に対するタスク単位のコンテキストとして作成することもできます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に送られる単一の instruction file です。Copilot に送るほとんどの chat や CLI リクエストに関係する、プロジェクト レベルの情報を記載します。たとえば、技術スタック、構築しているものの概要、ベスト プラクティス、その他の全体的なガイダンスです。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語、UI component の作成や unit test の追加などのタスクに関するガイドラインを提供できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成にのみ使用され、コード補完や next-edit suggestion には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction file と `applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は、[ほかの標準に沿った instruction file][custom-instructions-support]もサポートしています。AGENTS.md や CLAUDE.md ファイルも利用できます。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成を詳しく扱うことは、このワークショップの範囲外です。ただし、サンプル プロジェクトの例は代表的な方法を示しています。基本的な考え方は次のとおりです。

- `copilot-instructions.md` には、構築するものの説明、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルでは、ファイル種別（unit test、Astro component、データ レイヤー）や特定のタスクに関する具体的な命令を提供します。
- 自然な言葉を使い、ガイダンスを明確にします。コードの良い例と避けるべき例の両方を示します。

Instruction file の作り方にも AI の使い方にも、唯一の正解はありません。試行錯誤しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file のセットがあると便利です。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、多様なタスク向けの instruction file が含まれています。
>
> Copilot に instruction file の生成を手伝ってもらうこともできます。各 surface での操作は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init`）。関連する操作は、利用中の surface のレッスンで説明します。
>
> テンプレートや出発点を探す場合は、instruction file、カスタム エージェントなどを集めたリポジトリ [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

このリポジトリに含まれる instruction file を確認します。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスにも注目してください。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データ レイヤー、テストなどに関する instruction file を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、instruction を適用するファイルを示す glob（リポジトリのルートからの相対パス）を指定しています。この例では、`**/*.test.ts` などに一致するすべての TypeScript test ファイルが対象です。
5. このプロジェクトの unit test 作成に特化した命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などのほかの instruction file や、プロジェクト内の既存ファイルへのリンクを確認します。大きな instruction セットを小さく再利用可能なファイルに分け、コード生成時に Copilot が参考にする例を示せます。（記載されたパスはリポジトリのルートではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

ここで行う編集は、コード内ドキュメントを TSDoc の doc comment とファイル レベルのコメント ヘッダーで記述するというプロジェクト全体のルールを 1 つ追加することです。後続の演習で Issue を割り当てると、cloud agent がこのルールを読み取ります。

編集を始める前に、作業用ブランチを作成します。cloud agent は Issue の対象ブランチから instruction を読み取りますが、ここでは変更を整理してコミットします。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

先ほど説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。リポジトリのコーディング標準を記載して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準はありますが、コード内ドキュメントのルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、次の Markdown 行を追加します。これにより、Copilot にファイル コメント ヘッダーと TSDoc の doc comment を追加するよう指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は全体的なガイダンス向けのリポジトリ レベル（`.github/copilot-instructions.md`）にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。追加した doc comment ルールのようなプロジェクト全体の標準は、リポジトリ レベルのファイルに記載するのが適切です。

## Instruction の更新をコミット、プッシュ、マージする

Cloud agent は、Issue の対象ブランチにある instruction file を読み取ります。次の演習で Issue を Copilot に割り当てると、`main` からブランチが作成されます。そのため、cloud agent が新しい命令を使えるようにするには、変更を `main` に取り込む必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。次の演習で Issue に割り当てるとき、cloud agent はこれらの命令を読み取ります。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチ作成を省略して、`main` に直接コミットできます。ここでは実際のプロジェクトと同じ手順にするため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。このハーネスの後半で cloud agent が作成するプルリクエストをレビューするときに、この標準が適用されたことを確認できます。

次は、[Copilot cloud agent に初めて Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム instruction を書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
