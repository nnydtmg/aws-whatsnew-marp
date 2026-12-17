---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS IAM が Cross Organization Delegation and Access を発表

AWS Identity and Access Management launches Cross Organization Delegation and Access

**What's New** | 2026\-12\-16T23:00:00

---

## 概要

- AWS Identity and Access ManagementにCross Organization Delegation and Access（CODA）が追加され、パートナーやMSPが複数の顧客アカウントを安全に大規模管理できるようになりました。
- お客様は権限を承認し、いつでも取り消すことができます。

---

## 前提・背景

### 関連する最近の動向

- **S3 Cross\-Account Access \(2026\): Bucket Policy, IAM, KMS – Encore**
  Naming a specific role is tighter than \`arn:aws:iam::222222222222:root\`, which delegates the decisio...
  [詳細](https://encore.dev/articles/s3-cross-account-access)

- **AWSCODAServiceRolePolicy \- AWS Managed Policy**
  AWSCODAServiceRolePolicy Description: Allows AWS CODA to monitor the deployment of dele...

---

## 変更内容・新機能

-新機能はAWS Identity and Access ManagementのCross Organization Delegation and Access（CODA）です。
- サービスプロバイダーは一度アクセスをリクエストし、お客様が共有内容と期間を承認します。
- CODAはIAMロールをデプロイし、各エンジニアに短期間の認証情報を発行します。
- 監視、セキュリティ、パッチ適用、インシデント対応などの日常業務が可能になります。
- お客様はいつでもコンソールからアクセスを取り消すことができます。
- この更新はAWSパートナー、マネージドサービスプロバイダー、中央ITチームに適しています。

---

## まとめ

- AWS Identity and Access Management launches Cross Organization Delegation and Access について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/)

### 関連情報

- [S3 Cross\-Account Access \(2026\): Bucket Policy, IAM, KMS – Encore](https://encore.dev/articles/s3-cross-account-access)
- [AWSCODAServiceRolePolicy \- AWS Managed Policy](https://docs.aws.amazon.com/fr_fr/aws-managed-policy/latest/reference/AWSCODAServiceRolePolicy.html)
- [How AWS IAM Roles Work and Why They Matter](https://thinkcloudly.com/blog/how-aws-iam-roles-work)
- [AWS Delegated Administrator: Setup Guide \| CloudQuery Blog](https://www.cloudquery.io/blog/guide-aws-org-delegation?category=aws)
- [Medium](https://medium.com/@vaikuntaraojagalingi/cross-account-iam-access-architecture-f24b2d09abae)