---
title: "演習 0: 準備"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、環境を準備します。Tailspin Toys リポジトリのコピーを作成し、指示ファイルを編集して cloud agent の作業をレビューできる[codespace][codespaces]を起動します。

## ラボリポジトリをセットアップする

[テンプレート][template-repository]からリポジトリのインスタンスを作成します。作成したリポジトリには演習に必要なファイルが含まれます。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template** ボタンを選択し、自分のリポジトリを作成します。

   ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. イベント主催者の指示に従うか、GitHub Copilot を利用できる組織でリポジトリを作成します。

   ![リポジトリテンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）を記録します。

## codespace を作成する

[GitHub Codespaces][codespaces]は、ブラウザーからコードの作成、実行、デバッグができるクラウド開発環境です。

1. 作成したリポジトリを開きます。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** ボタンで新しい codespace を作成します。

   ![新しい codespace を作成する](../../../_images/ex0-create-codespace.png)

作成には数分かかる場合があります。終了するまでに、次の演習で使用する Copilot の機能を確認して構いません。

> [!CAUTION]
> codespace は次の演習でも使用します。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカルの[開発コンテナー][dev-containers]で実行できます。どちらも必要な前提環境を提供します。ローカルで実行する場合は、リポジトリを VS Codeで開き、プロンプトが表示されたら **Reopen in Container** を選択します。

## 概要

ラボリポジトリと codespace を作成しました。次の演習で、cloud agent が利用するカスタム指示を追加します。

## 次のステップ

[演習 1 - カスタム指示][next-lesson]に進みます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[next-lesson]: ../1-custom-instructions/
