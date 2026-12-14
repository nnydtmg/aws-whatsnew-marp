# AWS assistant が IAM 権限なしのコンソールユーザーにも一般ガイダンスを提供

The AWS assistant now provides general guidance to AWS Management Console users without IAM permissions

**カテゴリ:** What's New
**公開日:** 2026-12-14T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assistant-without-iam-permissions/)

このページでは、AWS What's Newで発表された「The AWS assistant now provides general guidance to AWS Management Console users without IAM permissions」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

IAM権限のないAWSマネジメントコンソールユーザーでも、追加費用なしでAWSアシスタントの一般ガイダンスを利用できるようになりました。管理者による設定は不要です。

## このアップデートで何が変わったか

今日より、AWS assistant は AWS Identity and Access Management (IAM) 権限の設定なしで、すべての AWS Management Console ユーザーに公開されている AWS の知識に基づく一般ガイダンスを提供します。追加費用は発生せず、管理者は特別な対応を行う必要がありません。既にフル権限を持つユーザーには変更がありません。IAM 権限のないユーザーの場合、アシスタントはアカウントリソースへはアクセスせず、会話履歴もサーバーに保存しません。例えば「Amazon S3 バケットでバージョニングを有効にするには？」と問うと、関連ドキュメントとコンソールページへのリンク付きの回答が得られます。一方「自分の S3 バケットを一覧表示して」といったアカウントリソースに関する質問には、アカウントリソースにアクセスできない旨を説明し、自分で回答を見つける手順を提示します。フル機能を利用するには、AWS assistant の設定から「Add permission」リンクで権限を設定するか、「Copy request to admin」で管理者

## 対象ユーザー

今日より、AWS assistant は AWS Identity and Access Management (IAM) 権限の設定なしで、すべての AWS Management Console ユーザーに公開されている AWS の知識に基づく一般ガイダンスを提供します。追加費用は発生せず、管理者は特別な対応を行う必要がありません。既にフル権限を持つユーザーには変更がありません。IAM 権限のないユーザーの場合、アシスタントはアカウントリソースへはアクセスせず、会話履歴もサーバーに保存しません。例えば「Amazon S3 バケットでバージョニングを有効にするには？」と問うと、関連ドキュメント

## 活用シーン

今日より、AWS assistant は AWS Identity and Access Management (IAM) 権限の設定なしで、すべての AWS Management Console ユーザーに公開されている AWS の知識に基づく一般ガイダンスを提供します。追加費用は発生せず、管理者は特別な対応を行う必要がありません。既にフル権限を持つユーザーには変更がありません。IAM 権限のないユーザーの場合、アシスタントはアカウントリソースへはアクセスせず、会話履歴もサーバーに保存しません。例えば「Amazon S3 バケットでバージョニングを有効にするには？」と問うと、関連ドキュメント

## 詳細

今日より、AWS assistant は AWS Identity and Access Management (IAM) 権限の設定なしで、すべての AWS Management Console ユーザーに公開されている AWS の知識に基づく一般ガイダンスを提供します。追加費用は発生せず、管理者は特別な対応を行う必要がありません。既にフル権限を持つユーザーには変更がありません。IAM 権限のないユーザーの場合、アシスタントはアカウントリソースへはアクセスせず、会話履歴もサーバーに保存しません。例えば「Amazon S3 バケットでバージョニングを有効にするには？」と問うと、関連ドキュメントとコンソールページへのリンク付きの回答が得られます。一方「自分の S3 バケットを一覧表示して」といったアカウントリソースに関する質問には、アカウントリソースにアクセスできない旨を説明し、自分で回答を見つける手順を提示します。フル機能を利用するには、AWS assistant の設定から「Add permission」リンクで権限を設定するか、「Copy request to admin」で管理者にリクエストを送信できます。本機能は AWS assistant が利用可能なすべてのリージョンの Management Console ユーザーに提供されます。IAM 権限のないユーザーのプロンプトは US East (N. Virginia) リージョンで処理されます。Limited access モードでは公開 AWS 知識のみから回答し、アカウントリソースやアカウント固有情報にはアクセスしません。フルアクセスには q:StartConversation、q:SendMessage、q:GetConversation、q:ListConversations の権限が必要で、AmazonQDeveloperAccess 管理ポリシーで付与できます。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assistant-without-iam-permissions/)