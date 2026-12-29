---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilot がクラウドで非同期に作業できます。GitHub 上で作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を行い、プルリクエストを作成します。

演習では、cloud agent が従うカスタム指示を追加し、GitHub Issue を割り当てます。作成された変更をレビューし、カスタムエージェントで作業方針を調整し、エージェントダッシュボードからセッションを監視・操作し、プルリクエストをレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 準備][ex0] | セットアップ | リポジトリと codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | cloud agent が従うカスタム指示を追加します |
| [2. Cloud Agent][ex2] | 非同期エージェント | Issue を Copilot cloud agent に割り当てます |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントをレビューして利用します |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視し操作します |
| [5. 結果の反復改善][ex5] | レビュー | プルリクエストをレビューし、結果を改善します |

## 準備

ワークショップに参加する前に、次を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを含む GitHub アカウント
- [ ] アカウントまたは組織で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合、確認済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できる場合があります。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除きます。Copilot Business または Enterpriseでは、組織管理者が有効化する必要があります。

> [!NOTE]
> このワークショップでは MCP を扱いません。MCP サーバーの利用については [CLI ワークショップ](../cli/) または [VS Code ワークショップ](../vscode/) を参照してください。

## はじめに

**[演習 0: 準備から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
