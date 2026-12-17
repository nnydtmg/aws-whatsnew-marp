---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS LambdaがレイヤーのリソースタグとABACを全バージョンでサポート

AWS Lambda now supports layers with tag\-based access control for all layer versions

**What's New** | 2026\-12\-17T08:00:00

---

## 概要

- AWS LambdaはレイヤーをAWSリソースとして扱い、タグベースのアクセス制御をすべてのレイヤーバージョンに適用できるようになりました。
- 本機能は、レイヤーを一括管理したいプラットフォームチームおよびセキュリティチームに適しています。

---

## 前提・背景

### 関連する最近の動向

- **ABAC with IAM Tags for Secure Claude AI Agent Access, Explained Simply \- DEV Community**
  Why ABAC Matters for AI Agents The hidden cost of static roles ABAC with tags lets you replace that...
  [詳細](https://dev.to/dineshgowtham/abac-with-iam-tags-for-secure-claude-ai-agent-access-explained-simply-pnf)

- **Attribute\-Based Access Control \(ABAC\): A 2026 Guide \| UTMStack**
 ...

---

## 変更内容・新機能

- AWS Lambdaは、レイヤーをAWSリソースとしてサポートするようになりました。
- レイヤーはレイヤーバージョンの親となり、タグベースのアクセス制御をすべてのレイヤーバージョンに適用できます。
- レイヤーとそのすべてのレイヤーバージョンを一括で共有または削除できるようになりました。
- 本アップデートは、プラットフォームチームおよびセキュリティチームに適しています。
- レイヤーの作成、閲覧、更新、削除、タグ付け、およびIAMポリシーによる権限管理が可能になります。

---

## まとめ

- AWS Lambda now supports layers with tag\-based access control for all layer versions について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-lambda-layers-resource-tags-abac/)

### 関連情報

- [ABAC with IAM Tags for Secure Claude AI Agent Access, Explained Simply \- DEV Community](https://dev.to/dineshgowtham/abac-with-iam-tags-for-secure-claude-ai-agent-access-explained-simply-pnf)
- [Attribute\-Based Access Control \(ABAC\): A 2026 Guide \| UTMStack](https://utmstack.com/attribute-based-access-control)
- [ABAC in AWS: tag\-based IAM policy example](https://cloudconsole.dev/iam/abac-tags)
- [One Account, Many Teams: Governing a Shared AWS AI Space Without Account Sprawl \| AWS re:Post](https://repost.aws/articles/ARB0DMSxshTumWwBd_ys_9cQ/one-account-many-teams-governing-a-shared-aws-ai-space-without-account-sprawl)
- [Medium](https://medium.com/@john.galt_28062/rbac-vs-abac-which-access-control-model-fits-your-data-a-plain-english-guide-with-code-c6f37894a1b2)