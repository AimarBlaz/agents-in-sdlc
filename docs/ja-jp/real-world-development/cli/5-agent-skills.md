---
title: "レッスン 5 - 品質チェックのスキルをカスタマイズして使用する"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズしてフィルター機能の検証に使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。コードが動作することを手動で確認し、instruction ファイルを使って規約に沿ったコードになるようにしています。では、テスト、Lint、継続的インテグレーション（CI）のほかの処理はどのように行うべきでしょうか。

このようなタスクには、**エージェントスキル**が最適です。スキルを使うと、Copilot はこれらの操作を適切に実行する方法を理解できます。

このレッスンでは、次の作業を行います。

- 既存の `quality-checks` スキルを確認します。
- 結果の形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys は、単体テスト、Lint、型チェックに `quality-checks` スキルを使用しています。チームでは、結果を読みやすくするためにレポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、再利用可能なタスク指示、実行可能なスクリプト、補助リソースをパッケージ化し、エージェントが必要に応じて読み込みます。スキルの中核はスキル名のフォルダーであり、その中の `SKILL.md` という Markdown ファイルです。この Markdown には、スキルの名前と説明を定義する frontmatter、概要、呼び出すタイミングのガイダンスが含まれます。フォルダーには、スクリプトやスキルが使用するほかのリソースを配置するサブフォルダーを含められます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルには、プロジェクトの既存コマンドを使用するため `SKILL.md` のみが含まれます。

スキルは、チームが共有して再利用できるリポジトリ資産としてプロジェクトの `.github/skills` フォルダーに配置するか、`~/.copilot/skills` にあるユーザースキルフォルダーに配置できます。

## スキルを確認する

Tailspin Toys チームが単体テスト、Lint、型チェックを実行するために作成した `quality-checks` スキルを確認します。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 冒頭の `name` と `description` を確認します。説明は、Copilot がスキルを呼び出すタイミングを判断する際に役立ちます。
3. 指示を読み、テストと Lint の処理を Copilot に案内する方法を確認します。
4. スキルにはまだ **Results output formatting** セクションが含まれていないことを確認します。

## 変更前にスキルを実行する

スキルは Copilot CLI から直接呼び出すか、自然言語で呼び出せます。Copilot にスキルの 3 つのチェックを実行するよう依頼します。

1. Interactive モードでフィルター機能の会話に戻ります。
2. 次のプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功したか、ツールが実際に報告した内容を示す、より適切なレポートが必要です。スキルを更新して、より有用なレポートを作成しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションをファイルの末尾に追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を加えたら、実際の動作を確認します。Copilot CLI は、会話を再起動せずに編集済みスキルを再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 変更前と同じプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使用しました。このレッスンでは、次の作業を完了しました。

- 単体テスト、Lint、型チェック用の `quality-checks` スキルを確認しました。
- 結果のレポート形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更はフィーチャープルリクエストでフィルター機能と一緒に含めます。次は、[Playwright MCP サーバー経由][next-lesson]で Copilot にサイトを直接操作させます。

## その他のスキル例

これらは追加の演習ではなく、コミュニティの参考例です。

- [Agent Skills specification][skill-spec]
- [Contribution workflow: `make-repo-contribution`][contribution-example]
- [Requirements documents: `prd`][prd-example]
- [Diagrams and a bundled export script: `drawio`][drawio-example]
- [Browser testing: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
