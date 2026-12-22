---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Organizationsがプライマリメール変更をマルチパーティ承認で保護

AWS Organizations now protects primary email with multi\-party approval

**What's New** | 2026\-12\-22T08:00:00

---

## 概要

- AWS Organizationsは管理アカウントのプライマリメールアドレス変更にマルチパーティ承認を導入し、複数承認と監査証跡で保護を強化いたします。
- 本機能は追加料金なしですべてのAWS商用リージョンでご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **AWS Organizations adds one\-time passcode verification for accepting organization invitations \| AWS Security Blog**
  AWS Organizations adds one\-time passcode verification for accepting organization invitations For the...
  [詳細](https://aws.amazon.com/blogs/security/aws-organizations-adds-one-time-verification-code-to-organization-invitations)

- **Medium**
  Ajay Shankar BP A...

---

## 変更内容・新機能

- 新機能は、管理アカウントのプライマリメールアドレス変更に対するAWS Organizationsのマルチパーティ承認です。
- ルートユーザーまたは適切な権限を持つIAMロールから変更を開始し、IAM Identity Centerユーザーの承認チームによる複数承認が必要になります。
- 依頼者のメール確認後に承認セッションが始まり、承認されれば自動反映、24時間以内に未承認なら変更されません。
- 監査証跡が提供され、すべてのAWS商用リージョンで追加料金なしでご利用いただけます。
- 本アップデートは、ルートユーザー単独変更を防ぎ、最小権限に従いたいお客様に適しております。
- 外部セキュリティツールへの依存を減らしたい組織にも有益です。

---

## まとめ

- AWS Organizations now protects primary email with multi\-party approval について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/multi-party-approval-primary-email/)

### 関連情報

- [AWS Organizations adds one\-time passcode verification for accepting organization invitations \| AWS Security Blog](https://aws.amazon.com/blogs/security/aws-organizations-adds-one-time-verification-code-to-organization-invitations)
- [Medium](https://medium.com/@ajayshankar17.bp/aws-multi-party-approval-mpa-stopping-the-one-person-one-mistake-problem-in-your-cloud-c85f4d797c9f)
- [AWS Organizations が組織への招待の承諾にワンタイムパスコード \(OTP\) 検証を追加 \| Amazon Web Services ブログ](https://aws.amazon.com/jp/blogs/news/aws-organizations-adds-one-time-verification-code-to-organization-invitations)
- [AWS Organizations Adds One\-Time Passcodes to Invitations: What Changes for Account Transfers and What to Fix First \| Cloud Security Wire](https://cloudsecuritywire.com/articles/aws-organizations-one-time-passcode-invitation-acceptance-account-transfer-hardening-guide-2026)
- [AWS Organizations introduces one\-time passcode...](https://daily.dev/posts/aws-organizations-introduces-one-time-passcode-verification-for-accepting-account-invitations-udv5lb54n)