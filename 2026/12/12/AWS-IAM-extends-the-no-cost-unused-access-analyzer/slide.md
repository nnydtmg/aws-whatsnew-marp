---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS IAMが無償の未使用アクセスアナライザーを全アカウントに拡大

AWS IAM extends the no-cost unused access analyzer to all accounts that disable role manager

**What's New** | 2026-12-11T08:00:00

---

## 概要

- AWS IAMはロールマネージャーを無効化した全アカウントに120日間の無償未使用アクセスアナライザーを提供するようになりました。
- アナライザーはロールや権限を変更せず未使用権限を報告するため、最小権限を目指すお客様に適しています。

---

## 前提・背景

### これまでの課題

今日より、AWS Identity and Access Management (IAM) はロールマネージャーを無効化したすべてのアカウントに対し、IAM Access Analyzer の無償未使用アクセスアナライザーをアカウントあたり1回、120日間提供します。以前は無償期間が90日間で、新しいAWSエクスペリエンスで作成されたアカウント（ロールマネージャーがデフォルトで有効）のみが対象でした。アナライザーはロールや権限を変更せず未使用権限を報告するため、最小権限に向けてロールを絞り込めま

---

### 関連する最近の動向

- **Apply least-privilege permissions to a role created automatically - AWS Identity and Access Management**
  [詳細]...

---

## 変更内容・新機能

今日より、AWS Identity and Access Management (IAM) はロールマネージャーを無効化したすべてのアカウントに対し、IAM Access Analyzer の無償未使用アクセスアナライザーをアカウントあたり1回、120日間提供します。以前は無償期間が90日間で、新しいAWSエクスペリエンスで作成されたアカウント（ロールマネージャーがデフォルトで有効）のみが対象でした。アナライザーはロールや権限を変更せず未使用権限を報告するため、最小権限に向けてロールを絞り込めます。既に無償アナライザーを所持しているアカウントでは、無償期間が90日から120日に延長されます（AWSがアナライザーを作成した日から起算）。このローンチ前にロールマネージャーを無効化し、まだ無償アナライザーを受けていないアカウントには、次回ロールマネージャーを無効化した時点で提供されます。無償期間終了後はAWSがアナライザーとファインディングを削除しますが、ロール・権限・課金は変更されません。継続してファインディングを取得する場合は、標準のIAM Access Analyzer価格で作成できま

---

## まとめ

- AWS IAM extends the no-cost unused access analyzer to all accounts that disable role manager について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/)

### 関連情報

- [Apply least-privilege permissions to a role created automatically - AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_role-manager_least-privilege.html)
- [IAM Access Analyzer simplifies inspection of unused access in your organization | AWS Security Blog](https://aws.amazon.com/blogs/security/iam-access-analyzer-simplifies-inspection-of-unused-access-in-your-organization)
- [AWS IAM Access Analyzer: The 6 Findings I See Most in Pre-Seed](https://matrixgard.com/blog/aws-iam-access-analyzer-findings-pre-seed-2026)
- [AWS IAM Role Manager Gives Lambda PowerUserAccess by Default](https://windowsforum.com/windows-news.4/aws-iam-role-manager-gives-lambda-poweruseraccess-by-default.442830)