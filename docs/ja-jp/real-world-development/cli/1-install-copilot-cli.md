---
title: "レッスン 1 - GitHub Copilot CLI をインストールする"
description: "Codespace に Copilot CLI をインストールして認証し、操作方法を確認して、あらかじめ用意されたフィルター Issue を見つけます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、ターミナルで動作する強力なエージェント型コーディングアシスタントです。コードベースの調査、コードの生成、コマンドの実行、外部ツールとの対話を、すべてコマンドラインから行えます。タスクを任せたり、変更を依頼したり、作業に集中したりできます。まずはツールをインストールします。幸い、すでに使い慣れているツールを使ってインストールできます。

このレッスンでは、次の作業を行います。

- npm を使って GitHub Copilot CLI をインストールします。
- GitHub アカウントで認証します。
- ワークショップのリポジトリを信頼し、簡単な会話を試します。
- 組み込みの GitHub MCP サーバーからフィルター Issue を見つけます。

## シナリオ

チームは、増加するバックログを処理するために AI エージェントの利用を始めようとしています。Copilot CLI は、その機能を多くの開発者がすでに使っているターミナルに提供します。このレッスンを終えるまでに、インストールと認証を完了し、ワークショップの残りで使える状態になります。

## Copilot CLI をインストールする

Copilot CLI は [npm][install-cli]、WinGet、Homebrew からインストールできます。GitHub Codespaces には Node.js があらかじめインストールされているため、npm を使用します。

1. Codespace に戻り、ターミナルを開きます。
2. Node.js がインストールされ、バージョン要件を満たしていることを確認します。

   ```bash
   node --version
   ```

   バージョン 24 以上が表示されます。

3. Copilot CLI をグローバルにインストールします。

   ```bash
   npm install -g @github/copilot
   ```

4. インストールを確認します。

   ```bash
   copilot --version
   ```

   バージョン番号が表示されます。

## GitHub で認証する

Copilot CLI を初めて起動すると、GitHub アカウントでの認証を求められます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. プロンプトが表示されたら、デバイスコードの手順に従って認証し、Copilot CLI を承認します。
3. Copilot CLI に次のプロンプトが表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. パスが Tailspin Toys リポジトリを示していることを確認し、**Yes, and remember this folder for future sessions** を選択して同意します。

> [!NOTE]
> Codespace では、GitHub セッション経由ですでに認証されている場合があります。認証プロンプトなしで Copilot CLI が起動した場合は、そのまま使用できます。

## 操作に慣れる

通常のシェルプロンプトで入力したコマンドは、Codespace で直接実行されます。Copilot CLI を起動した後は、自然言語をエージェントに送ります。スラッシュコマンドで会話を操作します。

1. `/model` を入力し、矢印キーで **Auto** を選択してから <kbd>Enter</kbd> を押し、もう一度 <kbd>Enter</kbd> を押して確定します。
2. `/help` を入力してインストール済みバージョンで利用できるコマンドを確認し、<kbd>Esc</kbd> を押してヘルプ画面を閉じます。
3. Copilot に簡単な質問をして、動作を確認します。

   ```plaintext
   What are the key files in this project?
   ```

4. 応答を読み、Copilot が回答前にリポジトリを調査することを確認します。
5. `/mcp list` を入力し、組み込みの GitHub MCP サーバーが利用可能であることを確認します。
6. Copilot にフィルター Issue を探すよう依頼します。

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. URL を開き、Issue を読みます。簡単な最初の変更を完了した後で、この Issue を使用します。

> [!TIP]
> 通常の Copilot CLI セッションは、ターミナルで現在チェックアウトされているブランチで動作します。worktree は自動的に作成されません。変更ごとにフィーチャーブランチを作成します。

## ワークショップのショートカットを使用する

Copilot CLI は通常、確立された権限の範囲外でツールを使用する前に確認します。このワークショップでは、承認プロンプトを削除するユーザー承認済みショートカット `--yolo` を指定して再起動し、演習に集中できます。

> [!CAUTION]
> `--yolo` はすべてのツール、パス、URL に対して完全な自動権限（`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls`）を有効にします。Codespace や VM などの分離された環境でのみ使用し、日常的な開発で既定のエイリアスとして設定しないでください。詳細は[ツールの使用を許可または拒否する方法][allow-all-warning]を参照してください。

このワークショップでは、後続のレッスンで Issue とプルリクエストを扱う読み取り/書き込み GitHub MCP ツールを有効にするために `--enable-all-github-mcp-tools` を使用します。Codespace はローカルコンピューターへのアクセスを制限しますが、認証済みの GitHub リソースは実際のリソースです。公開またはマージする前に変更をレビューしてください。

1. `/exit` を使って Copilot CLI を終了します。
2. リポジトリのルートから再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. プロジェクトに関する別の簡単な質問をして会話が機能することを確認し、`/exit` で終了します。

Copilot は会話を自動的に保存します。後で、指示を変更したりエージェントを追加したりした後は、`copilot --resume` を使って同じフィーチャーの会話とブランチに戻ります。

## まとめと次のステップ

おめでとうございます。このレッスンでは、次の作業を完了しました。

- npm を使って GitHub Copilot CLI をインストールしました。
- GitHub アカウントで認証しました。
- ワークショップのリポジトリを信頼し、簡単な会話を試しました。
- 組み込みの GitHub MCP サーバーからフィルター Issue を見つけました。

次は[最初の集中した変更を開始][next-lesson]し、Copilot CLI を使ってゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot CLI をインストールする][install-cli]
- [GitHub Copilot CLI の概要][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
