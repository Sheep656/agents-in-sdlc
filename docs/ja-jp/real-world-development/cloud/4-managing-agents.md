---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習では、ユーザー エクスペリエンスの改善と機能追加を目的に、Copilot cloud agent に 3 つの異なるタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェント ページ][agents-page]など、さまざまなツールで管理できます。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を確認し、進行中のセッションに追加の案内を送ることもできます。

このレッスンでは、次の操作を行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業をすでに進めているため、ライト モードも含めるのが自然です。エージェントの作業を案内し、ハイ コントラストだけでなくライト モードも追加してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインに表示されるタスクの一覧を確認します。コードベースのドキュメントの更新、ゲームを変更するための API の生成、Web サイトへのハイ コントラスト モードの追加など、Copilot に割り当てたタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。たとえば、リポジトリのチェックアウト、作業環境の作成、MCP サーバーのセットアップ、割り当てられたタスクを完了するための操作があります。

> [!NOTE]
> 表示される具体的な手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを表示し、追加で監視できます。

## cloud agent の作業に指示を追加する

実行中のタスクを確認したので、ハイ コントラスト モードに取り組んでいる Copilot に、ライト モードの切り替えも追加するよう依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。表示されるタイトルは、Copilot が付けた名前や作業状態によって異なります。

    ![mission control の Accessibility セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して Copilot が作業を始めるまで、数分待ちます。次のようなメッセージが表示されたら作業開始の目安です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot のエージェント ページで、作業中のセッションに指示を送るダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に反映することを確認します。

## Copilot に作業を任せる

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を終えた後、新しい依頼をワークフローに反映します。

今回も数分かかります。ここで少し休み、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視して案内する中心的な場所である、Copilot agents ページを確認しました。mission control では、進行中と完了済みのタスクを追跡し、実行中の作業をレビューし、進行中のタスクに追加の案内を送れます。

このレッスンでは、次の操作を行いました。

- mission control とエージェント ページで cloud agent のタスクを監視しました。
- 進行中のセッションに指示を送り、機能を追加するよう依頼しました。

Copilot がアクセシビリティ機能を作成している間に、次は Copilot が作成した[プルリクエストを改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
