---
title: "レッスン 12 - GitHub Pagesでサイトをデプロイする"
description: "GitHub Copilot app を使って Pages のワークフローを設定し、プルリクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って、Space Quiz を一般公開します。Copilot はワークフローの準備とデプロイ手順を案内できますが、変更をレビューし、サイトが公開されていることを確認する責任は学習者にあります。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages のデプロイ設定を依頼する。
- マージ前にワークフローとプルリクエストをレビューする。
- デプロイ状況を確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が簡単に試せる公開方法が必要です。GitHub Pages を使って単一ファイルのサイトを公開すると、サーバーやランタイムを追加せずに公開 URL を提供できます。

## Copilot にデプロイ準備を依頼する

> [!WARNING]
> プルリクエストの作成ではコードがコミットまたはプッシュされる場合があります。送信前に承認設定と対象リポジトリを確認してください。**Approve all** を使用すると、個別の確認プロンプトは表示されません。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. README がリポジトリに存在しない場合にのみ追加されることを確認します。
2. ワークフローのビルド、デプロイ、トリガー、権限など、プルリクエストの変更をレビューします。
3. ワークフローがマージされていないプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要なプルリクエストチェックが完了するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプルリクエストをマージし、リポジトリの Pages 設定を変更し、サイトを公開することを承認します。レビューと対象リポジトリ、プルリクエストの確認が完了してから送信してください。承認設定によっては確認プロンプトが表示されない場合があります。

レビューしたプルリクエストの番号を `<PR_NUMBER>` に置き換えて、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz のプルリクエスト、Build website、Upload artifact、Deploy to Pages のステップを含む GitHub Actions Deploy website の実行成功、公開された Space Quiz を示す3段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込めることを確認します。

エージェントが Pages を有効化またはマージできない場合は、指示された手順に従います。デプロイが成功し、公開サイトが読み込めることを確認するまでは完了と扱わないでください。

## 概要と次のステップ

Space Quiz を公開サイトとして利用できるようになり、エージェントの報告だけでなく実際のデプロイを確認しました。次は[レッスン 13: レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
