# AWS IAM Credential Broker がパブリックプレビューで利用可能に

AWS announces the public preview of AWS IAM Credential Broker

**カテゴリ:** What's New
**公開日:** 2026-11-29T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)

このページでは、AWS What's Newで発表された「AWS announces the public preview of AWS IAM Credential Broker」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWSはAWS IAM Credential Brokerのパブリックプレビューを発表し、アプリケーションやエージェントが既存のIDプロバイダー経由で外部システムへ安全にアクセスできるようになりました。本機能は、OAuth処理の再構築を避けたいチームに適しています。既存のOkta、Microsoft Entra ID、Auth0などのIDプロバイダーを通じて認証情報を取得し、IAMと連携して動作します。Snowflake、Databricks、Salesforce、AzureおよびGCPのサービスへ、OAuthや認証情報の処理を再構築せずに到達できます。すべての商用AWSリージョンでプレビュー期間は追加費用なしで利用可能です。

## このアップデートで何が変わったか

AWSは2026年11月29日、AWS IAM Credential Brokerのパブリックプレビューを発表しました。

各ベンダーのOAuth要件を考慮したプロバイダーテンプレートから始められるほか、カスタム設定で任意のOAuthプロバイダーを追加できます。認証情報はCredential Broker内に安全に保管され、OAuthの場合コードが受け取るのは短期間のアクセストークンのみです。長期有劵なシークレットはコード、設定、環境変数から排除されます。

## 対象ユーザー

アプリケーションやエージェントがSnowflake、Databricks、Salesforce、AzureおよびGCPのサービスへ、チームが各アプリでOAuthや認証情報の処理を再構築せずに到達できるようになります。Credential Brokerは、既存のOkta、Microsoft Entra ID、Auth0などのIDプロバイダーを通じて認証情報を取得し、IAMと連携して動作します。これにより、ワークロードは1つのアイデンティティでAWS内部と外部システムの両方にアクセスできます。

## 詳細

AWSは2026年11月29日、AWS IAM Credential Brokerのパブリックプレビューを発表しました。

アプリケーションやエージェントがSnowflake、Databricks、Salesforce、AzureおよびGCPのサービスへ、チームが各アプリでOAuthや認証情報の処理を再構築せずに到達できるようになります。Credential Brokerは、既存のOkta、Microsoft Entra ID、Auth0などのIDプロバイダーを通じて認証情報を取得し、IAMと連携して動作します。これにより、ワークロードは1つのアイデンティティでAWS内部と外部システムの両方にアクセスできます。

Credential BrokerはOAuthアクセストークンとAPIキーを一連のAPIで提供し、3つのOAuthフローをサポートします。
1. 機器間アクセス（クライアント認証情報フロー / client credentials）
2. ユーザー委譲アクセス（認可コードフロー / authorization code）
3. 代行アクセス（トークン交換 / token exchange / on-behalf-of）

各ベンダーのOAuth要件を考慮したプロバイダーテンプレートから始められるほか、カスタム設定で任意のOAuthプロバイダーを追加できます。認証情報はCredential Broker内に安全に保管され、OAuthの場合コードが受け取るのは短期間のアクセストークンのみです。長期有劵なシークレットはコード、設定、環境変数から排除されます。

アクセス制御は既存のIDプロバイダーで設定したポリシーに従い、各外部システムで追加の信頼設定は不要です。ユーザーは1回だけアクセスを承認し、Credential Brokerがバックグラウンドでトークンを更新するため、エージェントは再承認なしでタスクを完了できます。エージェントがユーザー代行で動作する場合、そのユーザーの権限のみが適用されます。外部システムはIAMと同様に、そのユーザーの権限を強制・監査できます。

AWS IAM Credential Brokerはすべての商用AWSリージョンでパブリックプレビューとして利用可能で、プレビュー期間は追加費用なしです。IAMコンソールまたはドキュメントから開始できます。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)