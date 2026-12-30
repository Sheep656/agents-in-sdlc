---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行したい場合や、Copilot に背景情報を伝えたい場合は、そのコンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot は何をすべきかだけでなく、どのように実行すべきかも理解できます。

この演習では、次の操作を行います。

- リポジトリのカスタム指示とパスで対象を指定した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメントの規約が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい規約を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更の**前と後**のプロンプトを比較しません。Copilot cloud agent は GitHub issue を使って非同期に動作するため、リアルタイムで並べて効果を示すのは難しいからです。後の演習で cloud agent が作成したプルリクエストをレビューするときに、この指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のようなものです。

- データ レイヤーには必ず単体テストを作成します。
- UI はダーク モードにし、現代的な見た目にします。
- TSDoc の doc コメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使い、Copilot がこれらの開発手法に沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件などのコンテキストを Copilot に渡し、コードの提案や生成結果を改善できます。希望するコーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体や、特定のファイルの種類向けに指示を作成できます。

指示ファイルは次の 2 種類です。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。使用する技術スタック、プロジェクトの概要、ベスト プラクティスなど、Copilot への多くのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の作業やファイルの種類向けに作成できます。TypeScript や Astro などの特定の言語、UI コンポーネントの作成、単体テストの追加などに向けたガイドラインを記載します。

> [!NOTE]
> IDE で作業する場合、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの指示ファイルと、`applyTo` フロントマターで対象が指定された `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの規格に基づく指示ファイルもサポートしています。[指示ファイルのサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成方法の全容はこのワークショップでは扱いませんが、サンプル プロジェクトには代表的な方法が含まれています。基本的には、次のようにします。

- `copilot-instructions.md` では、プロジェクトの説明、構成、全体に適用する規約など、プロジェクト レベルのガイダンスに集中します。
- `*.instructions.md` では、単体テスト、Astro コンポーネント、データ レイヤーなど、特定のファイルの種類やタスクに向けた指示を記載します。
- 自然な言葉で、分かりやすい例を使ってガイダンスを説明します。

指示ファイルの作成方法は 1 つではありません。AI のほかの使い方と同様に、試して調整しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な種類の指示ファイルがあると役立ちます。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、多くのタスク向けの指示が含まれています。
>
> Copilot に指示ファイルを作成してもらうこともできます。操作方法は環境によって異なります。たとえば、VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使います。各環境のレッスンで、関連する操作を説明します。
>
> テンプレートやひな形を探している場合は、指示ファイル、カスタム エージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに用意されている指示ファイルを確認しましょう。基本となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの短い説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** に関するガイダンスもあります。これらの指示は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob を指定しています。ここでは、たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象になります。
5. このプロジェクト向けの単体テスト作成の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などのほかの指示ファイルや、プロジェクト内のファイルへのリンクがあります。大きな指示を再利用可能な小さなファイルに分け、Copilot が参考にできる例を示せます。ここに記載されたパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング規約を説明していますが、コード内のドキュメントに関する要件はまだありません。次の手順で、TSDoc doc コメントとファイル コメント ヘッダーの規約を追加します。

## 新しいリポジトリ規約を追加する

ここで行う編集は、コード内に TSDoc doc コメントとファイル レベルのコメント ヘッダーを記述する、プロジェクト全体の規約を追加することです。cloud agent は、このハーネスの後半で割り当てる issue に取り組むときに、この規約を読み取ります。

編集する前に、作業ブランチを作成します。cloud agent は issue の対象ブランチから指示を読み取りますが、作業内容を整理してコミットするため、自分のブランチも作成します。

1. Codespace のターミナルで、ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。コーディング規約にドキュメントの要件を追加して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング規約が記載されていますが、コード内のドキュメントに関するルールがないため、生成されたヘルパーに doc コメントがありません。
3. 既存の規約のすぐ下に次の Markdown を追加し、ファイル コメント ヘッダーと TSDoc doc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したとおり、リポジトリ全体に適用する `.github/copilot-instructions.md` に指示を追加する方法と、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` に指示を追加する方法があります。今回追加する doc コメントの規約のようなプロジェクト全体の規約には、リポジトリ レベルのファイルが適しています。

## 指示をコミット、プッシュ、マージする

Cloud agent は、issue が対象とするブランチから指示ファイルを読み取ります。次の演習で Copilot に issue を割り当てるとき、Copilot は `main` からブランチを作成します。指示を読み取れるよう、変更を `main` にマージする必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを開いてマージします。次の演習で割り当てる issue に取り組むとき、cloud agent はこの指示を読み取ります。

> [!TIP]
> このワークショップで `main` を直接使う場合は、ブランチを作成せずに `main` にコミットしてもかまいません。実際のプロジェクトでの作業方法を再現するため、ここではブランチを作成しています。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルのコンテキストを利用する方法を確認し、リポジトリ全体に適用する規約を `.github/copilot-instructions.md` に追加しました。このハーネスで後から cloud agent が作成するプルリクエストを見るときに、その規約が反映されていることを確認できます。

次は[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [awesome-copilot - 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
