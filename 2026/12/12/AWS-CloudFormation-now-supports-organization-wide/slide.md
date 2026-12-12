---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS CloudFormationが組織全体でのプライベートタイプ共有をサポート

AWS CloudFormation now supports organization-wide private type sharing

**What's New** | 2026-12-09T19:53:00

---

## 概要

- AWS CloudFormationは、プライベートリソースタイプを一度登録するだけで、AWS Organizations 内の他アカウントに再登録せず共有できるようになりました。
- プラットフォームチームが承認済みのカスタムリソースタイプを公開し、メンバーアカウントのアプリケーションチームが同一の検証済みバージョンを利用できます。

---

## 前提・背景

### これまでの課題

- AWS CloudFormation で、組織全体のプライベートタイプ共有が可能に
- プライベートリソースタイプを一度登録するだけで、AWS Organizations 内の各アカウントに再登録せず共有できる
- 以前は複数アカウントで利用する場合、各アカウントごとに別々に登録する必要があり、運用オーバーヘッドとバージョンのずれが発生していた
- プラットフォームチームが承認済みのカスタムリソースタイプを管理アカウントから公開できる
- メンバーアカウントのアプリケーションチームが同一の検

---

### 関連する最近の動向

- **Sharing Private Resource Types - AWS CloudFormation User Guide**
  [詳細](https://docs.aws.amazon.com/AWSCloudFor...

---

## 変更内容・新機能

- AWS CloudFormation で、組織全体のプライベートタイプ共有が可能に
- プライベートリソースタイプを一度登録するだけで、AWS Organizations 内の各アカウントに再登録せず共有できる
- 以前は複数アカウントで利用する場合、各アカウントごとに別々に登録する必要があり、運用オーバーヘッドとバージョンのずれが発生していた
- プラットフォームチームが承認済みのカスタムリソースタイプを管理アカウントから公開できる
- メンバーアカウントのアプリケーションチームが同一の検証済みバージョンを利用できる
- すべての商用 AWS リージョンおよび AWS GovCloud (US) リージョンで利用可能

---

## まとめ

- AWS CloudFormation now supports organization-wide private type sharing について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-registry-org-sharing/)

### 関連情報

- [Sharing Private Resource Types - AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/registry-org-shared.html)
- [Announcing a new Public Registry for AWS CloudFormation - AWS](https://aws.amazon.com/about-aws/whats-new/2021/06/announcing-a-new-public-registry-for-aws-cloudformation)
- [Introducing a Public Registry for AWS CloudFormation | AWS News Blog](https://aws.amazon.com/blogs/aws/introducing-a-public-registry-for-aws-cloudformation)
- [Use third-party private extensions that have been shared with you](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/registry-private.md)
- [AWS CloudFormation product page](https://aws.amazon.com/cloudformation/)