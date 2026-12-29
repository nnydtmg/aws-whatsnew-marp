# Amazon RDS Blue/Green Deploymentsが暗号化変更を最小ダウンタイムでサポート

Amazon RDS Blue/Green Deployments now support changing database encryption with minimal downtime

**カテゴリ:** What's New
**公開日:** 2026\-12\-29T17:00:13
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-blue-green-encryption-changes/)

このページでは、AWS What's Newで発表された「Amazon RDS Blue/Green Deployments now support changing database encryption with minimal downtime」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon RDSのブルー/グリーンデプロイメントは、異なるKMSキーでの暗号化変更を最小限のダウンタイムで実施できるようになりました。本機能は、未暗号化データベースの暗号化やキー変更を必要とする本番運用者に適しております。

## このアップデートで何が変わったか

- 新機能は、Amazon RDSブルー/グリーンデプロイメントにおいて、グリーン環境をブルー環境とは異なるAWS KMSキーで暗号化できるようになったことです。
- 未暗号化データベースをAWSマネージドキーまたはカスタマーマネージドキーで暗号化したり、暗号化済みデータベースのKMSキーを別のキーへ変更したりできます。
- 対象のKMSキーでブルー/グリーンデプロイメントを作成し、レプリケーションで同期したうえで、最小限のダウンタイムで切り替えられます。
- 本機能はAmazon Aurora MySQL互換、Amazon Aurora PostgreSQL互換、Amazon RDS for MySQL、Amazon RDS for PostgreSQL、およびAmazon RDS for MariaDBのすべてのAWSリージョンでご利用いただけます。
- 本アップデートは、従来スナップショット復元で長時間の停止と手動調整が必要だった暗号化変更を、本番環境で最小限のダウンタイムで実施したいお客様に適しております。

## 対象ユーザー

- 新機能は、Amazon RDSブルー/グリーンデプロイメントにおいて、グリーン環境をブルー環境とは異なるAWS KMSキーで暗号化できるようになったことです。
- 未暗号化データベースをAWSマネージドキーまたはカスタマーマネージドキーで暗号化したり、暗号化済みデータベースのKMSキーを別のキーへ変更したりできます。
- 対象のKMSキーでブルー/グリーンデプロイメントを作成し、レプリケーションで同期したうえで、最小限のダウンタイムで切り替えられます。
- 本機能はAmazon Aurora MySQL互換、Amazon Aurora PostgreSQL互換、Amazon RDS for

## 詳細

- 新機能は、Amazon RDSブルー/グリーンデプロイメントにおいて、グリーン環境をブルー環境とは異なるAWS KMSキーで暗号化できるようになったことです。
- 未暗号化データベースをAWSマネージドキーまたはカスタマーマネージドキーで暗号化したり、暗号化済みデータベースのKMSキーを別のキーへ変更したりできます。
- 対象のKMSキーでブルー/グリーンデプロイメントを作成し、レプリケーションで同期したうえで、最小限のダウンタイムで切り替えられます。
- 本機能はAmazon Aurora MySQL互換、Amazon Aurora PostgreSQL互換、Amazon RDS for MySQL、Amazon RDS for PostgreSQL、およびAmazon RDS for MariaDBのすべてのAWSリージョンでご利用いただけます。
- 本アップデートは、従来スナップショット復元で長時間の停止と手動調整が必要だった暗号化変更を、本番環境で最小限のダウンタイムで実施したいお客様に適しております。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-blue-green-encryption-changes/)