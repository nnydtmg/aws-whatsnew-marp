---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS IAM Identity Center が複数の外部 ID プロバイダー接続をサポート

AWS IAM Identity Center now supports multiple external identity providers

**What's New** | 2026-12-16T08:00:00

---

## 概要

- AWS IAM Identity Centerは、単一インスタンスに最大3つの外部IDプロバイダーを接続できるようになりました。
- 本機能は、複数のIdPを持つ組織の管理を簡素化し、追加料金なしでご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **AWS IAM Identity Center: AD migration now keeps authentication and assignments (announced October 20, 2026)**
  AWS IAM Identity Center: AD migration now keeps authentication and assignments (announced October 20...
  [詳細](https://grantry.ai/blog/aws-iam-identity-center-migration-2026)

- **AWS IAM Identity Center Setup: 12 Steps [2026]**
  How to Set Up AWS IAM Identity Center:...

---

## 変更内容・新機能

新機能は、単一のIAM Identity Centerインスタンスに最大3つの外部IDプロバイダーを接続できることです。SAML 2.0のIdPであるOkta、Microsoft Entra ID、Ping Identityなどを接続でき、各IdPが独自のユーザーとグループをプロビジョニングします。ユーザーは既存の認証情報でサインインし、割り当てられたAWSアカウントとアプリケーションにアクセスできます。本アップデートは、複数のIdPにユーザーを持つ組織や、子会社・事業部門・買収企業のIdPを一元管理したいお客様に適しています。外部パートナーに独自のIdP経由でアクセスを付与したい場合にも有用であり、追加料金なしでご利用いただけます。

---

## まとめ

- AWS IAM Identity Center now supports multiple external identity providers について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/)

### 関連情報

- [AWS IAM Identity Center: AD migration now keeps authentication and assignments (announced October 20, 2026)](https://grantry.ai/blog/aws-iam-identity-center-migration-2026)
- [AWS IAM Identity Center Setup: 12 Steps [2026]](https://tech-insider.org/how-to-set-up-aws-iam-identity-center-2026)
- [Top 5 Cloud-Native IAM Platforms in 2026](https://startwithidentity.com/articles/top-5-cloud-native-iam-platforms)
- [Amazon EKS Now Supports Multiple External OIDC Identity Providers per Cluster | AWS Builder Center](https://builder.aws.com/content/3IucYDZuvwg3NzLetZrnoNUtbQf/amazon-eks-now-supports-multiple-external-oidc-identity-providers-per-cluster)
- [Managing identity source transition for AWS IAM Identity Center | AWS Security Blog](https://aws.amazon.com/blogs/security/managing-identity-source-transition-for-aws-iam-identity-center)