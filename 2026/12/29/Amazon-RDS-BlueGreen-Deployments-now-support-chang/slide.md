---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon RDS Blue/Green Deploymentsが暗号化変更を最小ダウンタイムでサポート

Amazon RDS Blue/Green Deployments now support changing database encryption with minimal downtime

**What's New** | 2026\-12\-29T17:00:13

---

## 概要

- Amazon RDSのブルー/グリーンデプロイメントは、異なるKMSキーでの暗号化変更を最小限のダウンタイムで実施できるようになりました。
- 本機能は、未暗号化データベースの暗号化やキー変更を必要とする本番運用者に適しております。

---

## 前提・背景

### これまでの課題

- 新機能は、Amazon RDSブルー/グリーンデプロイメントにおいて、グリーン環境をブルー環境とは異なるAWS KMSキーで暗号化できるようになったことです。
- 未暗号化データベースをAWSマネージドキーまたはカスタマーマネージドキーで暗号化したり、暗号化済みデータベースのKMSキーを別のキーへ変更したりできます。
- 対象のKMSキーでブルー/グリーンデプロイメントを作成し、レプリケーションで同期したうえで、最小限のダウンタイムで切り替えられます。
- 本機能はAmazon Aurora

---

### 関連する最近の動向

- **Amazon RDS simplifies encryption changes and cross\-account snapshot restores \- AWS**
  Amazon RDS simplifies ...

---

## 変更内容・新機能

- 新機能は、Amazon RDSブルー/グリーンデプロイメントにおいて、グリーン環境をブルー環境とは異なるAWS KMSキーで暗号化できるようになったことです。
- 未暗号化データベースをAWSマネージドキーまたはカスタマーマネージドキーで暗号化したり、暗号化済みデータベースのKMSキーを別のキーへ変更したりできます。
- 対象のKMSキーでブルー/グリーンデプロイメントを作成し、レプリケーションで同期したうえで、最小限のダウンタイムで切り替えられます。
- 本機能はAmazon Aurora MySQL互換、Amazon Aurora PostgreSQL互換、Amazon RDS for MySQL、Amazon RDS for PostgreSQL、およびAmazon RDS for MariaDBのすべてのAWSリージョンでご利用いただけます。
- 本アップデートは、従来スナップショット復元で長時間の停止と手動調整が必要だった暗号化変更を、本番環境で最小限のダウンタイムで実施したいお客様に適しております。

---

## まとめ

- Amazon RDS Blue/Green Deployments now support changing database encryption with minimal downtime について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-blue-green-encryption-changes/)

### 関連情報

- [Amazon RDS simplifies encryption changes and cross\-account snapshot restores \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-simplifies-encryption-changes-cross-account-snapshot-restores)
- [Amazon RDS Encryption Gets Easier: Change KMS Keys on Restore and Restore Shared Snapshots • Vinish.Dev](https://vinish.dev/amazon-rds-encryption-kms-key-restore-cross-account-snapshots)
- [RDS Encryption Changes on Restore and Direct Cross\-Account Snapshot Restores \- DEV Community](https://practicaldev-herokuapp-com.freetls.fastly.net/damogallagher/rds-encryption-changes-on-restore-and-direct-cross-account-snapshot-restores-4akf)
- [Amazon RDS simplifies encryption… · AWS stack updates · Assembly](https://assembly.cloud/resources/aws-updates/amazon-rds-simplifies-encryption-changes-and-cross-account-snapshot-restores-2026-12-17)
- [Has anyone got RDS Blue/Green TargetKmsKeyId working? \| AWS re:Post](https://repost.aws/questions/QU-Cylx42rQIOdqaaDexjxqg/has-anyone-got-rds-blue-green-targetkmskeyid-working?sc_ichannel=ha&sc_ilang=en&sc_isite=repost&sc_iplace=hp&sc_icontent=QU-Cylx42rQIOdqaaDexjxqg&sc_ipos=2)