---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon S3 Tables がテーブルレプリケーション向け CloudWatch メトリクスをサポート

Amazon S3 Tables now support CloudWatch metrics for table replication

**What's New** | 2026-12-08T08:00:00

---

## 概要

- Amazon S3 Tablesはテーブルレプリケーション向けCloudWatchメトリクスに対応し、レプリカの最新性や遅延を1分ごとに監視できるようになりました。
- 単一テーブルから名前空間・テーブルバケット単位までの表示とアラーム設定が可能です。

---

## 前提・背景

### 関連する最近の動向

- **Amazon S3 Tables now support CloudWatch metrics for table replication - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/s3-tables-cloudwatch-metrics)

- **Document history - Amazon Simple Storage Service**
  [詳細](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WhatsNew.html)

- **Announcing replication support and Intelligent-Tiering for Amazon S3 Tables**
...

---

## 変更内容・新機能

Amazon S3 Tablesがテーブルレプリケーション向けのAmazon CloudWatchメトリクスをサポートしました。各レプリカテーブルの最新状態を1分ごとに追跡できます。レプリケーションレイテンシー、レプリケーション待ちの更新、および更新の成功可否を把握できます。単一テーブル、または名前空間やテーブルバケット単位でメトリクスを表示できます。CloudWatchアラームにより、しきい値超過時に通知を受け取れます。メトリクスはS3 Tablesレプリケーションが利用可能なすべてのAWSリージョンで利用できます。Amazon S3コンソール、AWS SDKs、S3 Tables API、またはAWS CLIを使って各レプリケーション宛先に対して有効化でき、標準のCloudWatch料金が適用されます。

---

## まとめ

- Amazon S3 Tables now support CloudWatch metrics for table replication について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/s3-tables-cloudwatch-metrics/)

### 関連情報

- [Amazon S3 Tables now support CloudWatch metrics for table replication - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/s3-tables-cloudwatch-metrics)
- [Document history - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WhatsNew.html)
- [Announcing replication support and Intelligent-Tiering for Amazon S3 Tables](https://aws.amazon.com/cn/blogs/aws/announcing-replication-support-and-intelligent-tiering-for-amazon-s3-tables)
- [Amazon S3 Tables now support Amazon CloudWatch metrics](https://aws.amazon.com/about-aws/whats-new/2025/11/amazon-s3-tables-cloudwatch-metrics)