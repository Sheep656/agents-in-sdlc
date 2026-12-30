---
title: "演習 6 - GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← 前のレッスン: エージェントの監視と管理][previous-lesson] |
| :-- |

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスを改善するいくつかのタスクに GitHub Copilot と取り組みました。エージェント モードでクライアントとサーバーにまたがるフィルタリングを追加し、Playwright MCP サーバーでブラウザーから手動テストしました。その後、カスタム エージェントを使ってハイ コントラストとライト モードの切り替えなど、アクセシビリティ機能を実装し、作業中のセッションに追加の指示を送って機能を拡張しました。次は、ローカルの作業を公開し、チームと同じ方法でレビューします。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。Copilot が作成したものには、引き続き適切なレビューが必要です。そこで、codespace からアクセシビリティの変更をプッシュし、プルリクエストを開いて、チームのほかのメンバーが参加する前に差分を確認します。

## アクセシビリティ機能を公開する

[演習 4][exercise-4] と [演習 5][exercise-5] でアクセシビリティ カスタム エージェントを使って実装したハイ コントラストとライト モードの切り替えは、コミット済みの変更として codespace にあります。ブランチにプッシュしてプルリクエストを作成し、チームのほかのメンバーにレビューしてもらいましょう。

1. codespace に戻ります。
2. VS Code で **Source Control** ビューを開きます。
3. アクセシビリティの変更がコミット済みであることを確認します。演習 5 の未コミットの変更がある場合は、ステージングして、`Add high-contrast and light-mode toggles` など、内容が分かるメッセージでコミットします。
4. **Publish Branch** を選択してブランチを公開します。または **...** メニューから **Push** を選択します。
5. VS Code から github.com で新しいブランチを開くよう促されたら、そのプロンプトを受け入れます。リポジトリに手動で移動し、ブランチのバナーで **Compare & pull request** を選択してもかまいません。
6. 分かりやすいタイトル (例: `Add high-contrast and light-mode toggles`) と、実施した内容と理由をまとめた簡単な説明を入力します。
7. **Create pull request** を選択します。
8. PR を開いたら、**Files changed** タブを選択し、作業全体をレビューします。特に次の点を確認してください。
   - モードを切り替える UI コンポーネント
   - ユーザー設定を保存する local storage の使用
   - ハイ コントラストとライト モードの CSS またはスタイルの変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード

9. **Conversation** タブに戻ります。
10. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

    ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

11. ワークフローが完了するまで待ちます。問題がなければ成功するはずです。

> [!TIP]
> アクセシビリティの作業を別の視点から確認したい場合は、PR コメントで `@copilot` をメンションし、「この PR に追加の WCAG の問題がないかレビューしてください」や「キーボード ナビゲーションの改善を提案してください」などと依頼します。Copilot はコメントに対応する新しいセッションを開始します。

## オプションの演習 - ローカルでさらに試す

IDE でエージェントと反復して作業することもスキルの 1 つです。身に付けるには繰り返しが必要です。VS Code から実行できる追加セッションのアイデアを紹介します。

- ゲーム詳細ページに支援者向けの関心フォームを追加します。
- ゲーム一覧ページにページネーションを実装します。
- `src/lib/` のデータ アクセス ヘルパーに入力検証とエラー処理を追加します。
- アクセシビリティ エージェントの対象範囲を広げ、サイト全体のキーボード フォーカス順序を監査するなどの作業を行います。

## まとめ

おめでとうございます。VS Code ハーネスを完了しました。このラボでは、次の操作を行いました。

- **Playwright MCP で機能を手動テストしました。** Playwright MCP サーバーを追加し、プルリクエストを開く前に Copilot にブラウザーを操作させてフィルタリング機能を検証しました。
- **エージェント モードでスタック全体の変更を連携して進めました。** 1 つのセッションで、クライアント、サーバー、テストにまたがるフィルタリング機能を追加しました。
- **カスタム エージェントを使いました。** エージェント ピッカーでアクセシビリティに特化したカスタム エージェントを選択し、リポジトリでハイ コントラスト モードを実装する様子を確認しました。
- **エージェント セッションを管理して案内しました。** 提案された変更をインラインでレビューし、必要なものを受け入れ、ライト モードを追加するフォローアップで作業を拡張しました。
- **プルリクエストで一連の作業を完了しました。** ローカルの作業を公開し、チームと同じ方法で全体をレビューしました。

## 振り返りと次のステップ

これで必須の VS Code ハーネスは完了です。ここでワークショップを終えてもかまいません。

Copilot のエージェント機能についてさらに知りたい場合は、ほかのハーネスで異なる環境から関連するシナリオに取り組めます。

- 💻 **[CLI ハーネス](../../cli/)** — Plan モードと Autopilot モード、スキル、カスタム QA エージェント、Playwright MCP、Agent Merge、コンテキストを引き継ぐ方法を使い、ターミナルからレビュー済みの変更を 2 つリリースします。
- ☁️ **[Cloud agent ハーネス](../../cloud/)** — cloud agent への issue の割り当て、エージェント ページでのセッションの監視、プルリクエストでの非同期な反復作業を行います。

このワークショップで始めた作業を続けることもできます。[awesome-copilot][awesome-copilot] には、自分のプロジェクトに応用できる指示ファイル、カスタム エージェント、スキルが豊富にあります。

オプションの拡張として、[オプション: Foundry を組み込む][exercise-7]では、VS Code と Microsoft Foundry Toolkit を使ってモデルを準備し、Backer Concierge をデプロイしてサイトに接続します。

## リソース

- [GitHub Copilot][github-copilot]
- [VS Code の Copilot Chat][copilot-chat-vscode]
- [エージェント モードを使う][agent-mode]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
