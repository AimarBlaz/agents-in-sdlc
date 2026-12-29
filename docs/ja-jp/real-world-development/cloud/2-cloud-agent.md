---
title: "演習 2 - Cloud Agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: カスタム指示][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

この演習では、Copilot cloud agent に GitHub Issue を割り当て、リポジトリのバックグラウンドで作業させます。

## Issue を割り当てる

1. リポジトリの **Issues** タブを開きます。
2. 対象の Issue を選択します。
3. 担当者として **Copilot** を割り当てます。
4. エージェントが作業を開始し、リポジトリを調査してプルリクエストを作成するまで待ちます。

> [!NOTE]
> Cloud agent はローカルセッションではなく、GitHub 上で非同期に作業します。作業中でもリポジトリの別の作業を進められます。

## セッションを監視する

エージェントダッシュボードでセッションを確認します。割り当てたタスク、進捗、変更、エラーを確認し、必要に応じて追加の指示を送ります。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
