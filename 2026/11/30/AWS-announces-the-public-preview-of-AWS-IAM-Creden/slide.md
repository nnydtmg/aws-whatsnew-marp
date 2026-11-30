---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS IAM Credential Broker がパブリックプレビューで利用可能に

AWS announces the public preview of AWS IAM Credential Broker

**What's New** | 2026-11-29T08:00:00

---

## 概要

- AWSはAWS IAM Credential Brokerのパブリックプレビューを発表し、アプリケーションやエージェントが既存のIDプロバイダー経由で外部システムへ安全にアクセスできるようになりました。
- 本機能は、OAuth処理の再構築を避けたいチームに適しています。
- 既存のOkta、Microsoft Entra ID、Auth0などのIDプロバイダーを通じて認証情報を取得し、IAMと連携して動作します。
- Snowflake、Databricks、Salesforce、Azur...

---

## 前提・背景

### 関連する最近の動向

- **AWS announces the public preview of AWS IAM Credential Broker**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)

- **AWS IAM Credential Broker documentation**
  [詳細](https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker.html)

---

## 変更内容・新機能

AWSは2026年11月29日、AWS IAM Credential Brokerのパブリックプレビューを発表しました。

各ベンダーのOAuth要件を考慮したプロバイダーテンプレートから始められるほか、カスタム設定で任意のOAuthプロバイダーを追加できます。認証情報はCredential Broker内に安全に保管され、OAuthの場合コードが受け取るのは短期間のアクセストークンのみです。長期有効なシークレットはコード、設定、環境変数から排除されます。

---

## まとめ

- AWS announces the public preview of AWS IAM Credential Broker について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)

### 関連情報

- [AWS announces the public preview of AWS IAM Credential Broker](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)
- [AWS IAM Credential Broker documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker.html)