---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合は、そのガイダンスを Copilot が利用できるようにします。[Instruction file][instruction-files]には、必要なコードだけでなく、そのコードをどのように構成するかも記載できます。フィルタリング機能を構築したので、Copilot が使った instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file がエージェントに伝わる仕組みを確認します。
- コーディング標準が適用されるよう instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。次のような内容です。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、用途、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。該当する場合は、注入可能な `db` 引数も説明します。
- 再利用可能な Astro component には `Props` の契約を記述し、関連するコードの変更時にコメントを最新の状態に保ちます。
- 既存の書式設定と lint のガイダンスを維持します。

Instruction file を使い、Copilot がこれらのプラクティスに沿ってタスクを実行するために必要な情報を渡します。

## Instruction file

Custom instruction を使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解させることができます。適切な提案やコード スニペットを得やすくなり、好みのコーディング規約、使用するライブラリ、コードに含めるコメントの種類などを指定できます。命令はリポジトリ全体に適用することも、特定のファイル種別に対するタスク単位のコンテキストとして作成することもできます。

Instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に送られる単一の instruction file です。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスクに関するガイドラインを提供します。

> [!NOTE]
> ほかの instruction 形式とそのサポート状況は、環境によって異なります。特定の形式を前提とする前に、[カスタム命令のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction file を確認する

スターター プロジェクトには、すでに複数の instruction file が含まれています。変更を加える前に、既存のファイルを確認して効果を確かめましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディングのガイダンスを確認します。これらの命令は、このリポジトリで Copilot と行うすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、instruction を適用するファイルを示す glob を指定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file やプロジェクト内の既存ファイルへのリンクを確認します。これにより、大きな instruction セットを小さく再利用可能なファイルに分け、Copilot が参考にする例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

すでにあるファイルは良い出発点ですが、まだ不足があります。中核となる `copilot-instructions.md` を変更し、新しく生成する TypeScript に TSDoc comment を追加するようにします。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** というセクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。更新した instruction を保存したら、機能のコンテキストを保ったまま会話を終了して再開します。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチでリポジトリのルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新済みのガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認します。新たに生成された TSDoc comment がコードを正確に説明していることを確かめます。

## まとめと次のステップ

Copilot が instruction file からコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file がエージェントに伝わる仕組みを確認しました。
- コーディング標準が適用されるよう instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` skill を[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI にカスタム命令を追加する][instruction-files]
- [カスタム命令のサポート][custom-instructions-support]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
