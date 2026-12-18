---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon S3サーバーアクセスログがAmazon CloudWatch経由のフィールド選択に対応

Amazon S3 server access logs now support field selection through Amazon CloudWatch

**What's New** | 2026\-12\-17T17:00:00

---

## 概要

- Amazon S3サーバーアクセスログはAmazon CloudWatch経由でフィールド選択に対応し、不要なフィールドを除外して保存および取り込みコストを削減できるようになりました。
- 本機能はセキュリティ、監柄、コスト分析を行うお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **Log format in CloudWatch Logs \- Amazon Simple Storage Service**
  Log format in CloudWatch Logs Log record fields The following table describes the fields in each ser...
  [詳細](https://docs.aws.amazon.com/AmazonS3/latest/userguide/sal-cw-log-format.html)

- **S3 Server Access Logs: How to Enable Them \(Console, CLI, Terraform\), the Log Format Field by Field, Athena and CloudWa...

---

## 変更内容・新機能

-新機能は、Amazon CloudWatch Logs経由で配信されるAmazon S3サーバーアクセスログにおいて、含めるログフィールドを選択できることです。
-不要なフィールドを除外することで、ログのサイズならびに保存および取り込みのコストを削減できます。
-セキュリティ、監柄、またはコスト分析に必要な詳細のみを保持できます。
-本機能は今後数週間ですべてのAWSリージョンに展開されます。
-本アップデートは、ログコストの削減を希望されるお客様およびセキュリティ、監柄、コスト分析を実施されるお客様に適しております。

---

## 効果・メリット

- -新機能は、Amazon CloudWatch Logs経由で配信されるAmazon S3サーバーアクセスログにおいて、含めるログフィールドを選択できることです。
- -不要なフィールドを除外することで、ログのサイズならびに保存および取り込みのコストを削減できます。
- -セキュリティ、監柄、またはコスト分析に必要な詳細のみを保持できます。

---

## まとめ

- Amazon S3 server access logs now support field selection through Amazon CloudWatch について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-server-access-logs-field-selection-cloudwatch)

### 関連情報

- [Log format in CloudWatch Logs \- Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/sal-cw-log-format.html)
- [S3 Server Access Logs: How to Enable Them \(Console, CLI, Terraform\), the Log Format Field by Field, Athena and CloudWatch Logs Queries, Cost, vs CloudTrail, and Why Logs Go Missing](https://www.logeshwaran.org/2026/10/s3-server-access-logs.html)
- [Connection logs \- Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/connection-logs.html)
- [Finding Amazon S3 cost savings with natural language using AWS Quick and S3 Tables \| AWS Storage Blog](https://aws.amazon.com/blogs/storage/finding-amazon-s3-cost-savings-with-natural-language-using-aws-quick-and-s3-tables)
- [Using Amazon S3 Server Access Logs with Amazon CloudWatch Logs \| AWS Cloud Operations Blog](https://aws.amazon.com/blogs/mt/using-amazon-s3-server-access-logs-with-amazon-cloudwatch-logs)