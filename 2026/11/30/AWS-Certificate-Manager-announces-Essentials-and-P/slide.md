---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Certificate ManagerがEssentialsとProプランの一般提供を発表

AWS Certificate Manager announces Essentials and Pro plans

**What's New** | 2026-11-29T22:30:00

---

## 概要

- AWS Certificate ManagerはEssentialsおよびProプランを一般提供いたしました。
- これにより、マルチアカウント環境の中央セキュリティおよびプラットフォームチームが証明書を一箇所で管理できるようになり、パブリック証明書は追加料金なしでございます。

---

## 前提・背景

### これまでの課題

AWS Certificate Manager (ACM) が ACM plans（Essentials / Pro）の一般提供を発表。マルチアカウントAWS環境の中央セキュリティおよびプラットフォームチームが、組織内の複数アカウント・複数リージョンにまたがる証明書を一箇所で確認し、操作できるようになる。以前はアカウントごと・リージョンごとにサインインするか、クロスアカウントスクリプトを自前構築する必要があった。開始方法は、AWS Organizations の管理アカウントから ACM コンソ

---

### 関連する最近の動向

- **AWS Certificate Manager announces Essentials and Pro plans - AWS**
  [詳細](https://aws.amazon.com/about-aws/what...

---

## 変更内容・新機能

AWS Certificate Manager (ACM) が ACM plans（Essentials / Pro）の一般提供を発表。マルチアカウントAWS環境の中央セキュリティおよびプラットフォームチームが、組織内の複数アカウント・複数リージョンにまたがる証明書を一箇所で確認し、操作できるようになる。以前はアカウントごと・リージョンごとにサインインするか、クロスアカウントスクリプトを自前構築する必要があった。開始方法は、AWS Organizations の管理アカウントから ACM コンソールでプランを選択する。

プランの特徴:
- パブリック証明書、プライベート証明書、インポートした ACM 証明書を一つのインベントリで確認
- メンバーアカウントの ACM 証明書に、各アカウントへサインインせずに操作可能
- AWS Workload Credentials Provider 4.0.1 以降のエンドポイントテレメトリにより、証明書の利用場所を可視化
- Pro プランでは AWS Private CA が直接発行した証明書や、Private CA 自体とその証明書への操作

---

## まとめ

- AWS Certificate Manager announces Essentials and Pro plans について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/)

### 関連情報

- [AWS Certificate Manager announces Essentials and Pro plans - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/)
- [AWS Certificate Manager Pricing](https://aws.amazon.com/certificate-manager/pricing)
- [AWS Certificate Manager](https://aws.amazon.com/certificate-manager/)