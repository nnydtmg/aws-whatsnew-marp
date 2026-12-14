---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS assistant が IAM 権限なしのコンソールユーザーにも一般ガイダンスを提供

The AWS assistant now provides general guidance to AWS Management Console users without IAM permissions

**What's New** | 2026-12-14T08:00:00

---

## 概要

- IAM権限のないAWSマネジメントコンソールユーザーでも、追加費用なしでAWSアシスタントの一般ガイダンスを利用できるようになりました。
- 管理者による設定は不要です。

---

## 前提・背景

### 関連する最近の動向

- **Getting started with the AWS assistant**
  [詳細](https://docs.aws.amazon.com/assistant/latest/userguide/getting-started.html)

- **Control IAM user access to the AWS Management Console**
  [詳細](https://docs.aws.amazon.com/IAM/latest/UserGuide/console_controlling-access.html)

- **The AWS assistant now provides general guidance to AWS Management Console users without IAM permissio...

---

## 変更内容・新機能

今日より、AWS assistant は AWS Identity and Access Management (IAM) 権限の設定なしで、すべての AWS Management Console ユーザーに公開されている AWS の知識に基づく一般ガイダンスを提供します。追加費用は発生せず、管理者は特別な対応を行う必要がありません。既にフル権限を持つユーザーには変更がありません。IAM 権限のないユーザーの場合、アシスタントはアカウントリソースへはアクセスせず、会話履歴もサーバーに保存しません。例えば「Amazon S3 バケットでバージョニングを有効にするには？」と問うと、関連ドキュメントとコンソールページへのリンク付きの回答が得られます。一方「自分の S3 バケットを一覧表示して」といったアカウントリソースに関する質問には、アカウントリソースにアクセスできない旨を説明し、自分で回答を見つける手順を提示します。フル機能を利用するには、AWS assistant の設定から「Add permission」リンクで権限を設定するか、「Copy request to admin」で管理者

---

## ユースケース

今日より、AWS assistant は AWS Identity and Access Management (IAM) 権限の設定なしで、すべての AWS Management Console ユーザーに公開されている AWS の知識に基づく一般ガイダンスを提供します。追加費用は発生せず、管理者は特別な対応を行う必要がありません。既にフル権限を持つユーザーには変更がありません。IAM 権限のないユーザーの場合、アシスタントはアカウントリソースへはアクセスせず、会話履歴もサーバーに保存しません。例えば「Amazon S3 バケットでバージョニングを有効にするには？」と問うと、関連ドキュメント

---

## まとめ

- The AWS assistant now provides general guidance to AWS Management Console users without IAM permissions について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assistant-without-iam-permissions/)

### 関連情報

- [Getting started with the AWS assistant](https://docs.aws.amazon.com/assistant/latest/userguide/getting-started.html)
- [Control IAM user access to the AWS Management Console](https://docs.aws.amazon.com/IAM/latest/UserGuide/console_controlling-access.html)
- [The AWS assistant now provides general guidance to AWS Management Console users without IAM permissions](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assistant-without-iam-permissions/)