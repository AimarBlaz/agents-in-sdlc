---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 準備][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI が特定の方法で作業する必要がある場合、Copilot が参照できるコンテキストを提供します。[カスタム指示][custom-instructions-support]では、リポジトリ固有のコーディング規約やドキュメント規約を説明できます。

この演習では、次の作業を行います。

- リポジトリ全体のカスタム指示を確認する。
- プロジェクト共通のドキュメント規約を `.github/copilot-instructions.md` に追加する。

## カスタム指示ファイルを確認する

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要、エージェント向けメモ、コード規約、スクリプト、リポジトリ構成などを確認します。
3. `.github/instructions` フォルダーで、各ファイルの対象範囲と目的を確認します。
4. `applyTo` フィールドを含む指示ファイルを確認し、ファイル種別ごとのガイダンスを把握します。

## リポジトリ規約を追加する

1. 新しいブランチを作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開きます。
3. **Code formatting requirements** セクションを確認します。
4. 次の規約を Markdown の既存項目の下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. ファイルを保存します。

## コミット、プッシュ、マージを行う

Cloud agent は Issue の対象ブランチから指示を読み取ります。変更を `main` に反映してから次の演習に進みます。

1. ファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. GitHubでプルリクエストを作成し、`main` にマージします。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
