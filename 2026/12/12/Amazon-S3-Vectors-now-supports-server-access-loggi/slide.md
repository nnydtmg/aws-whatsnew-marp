---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon S3 Vectors がサーバーアクセスログに対応

Amazon S3 Vectors now supports server access logging

**What's New** | 2026-12-11T14:00:00

---

## 概要

- Amazon S3 Vectorsがサーバーアクセスログに対応し、ベクターバケットへのリクエストを詳細に記録できるようになりました。
- ベクターの書き込みやクエリを追跡し、セキュリティ監査、アクセス分析、コスト帰属を支援します。
- ログ配信は追加料金なしで、ログファイルのストレージ料金のみが発生します。
- 既存のS3サーバーアクセスログと同一形式のため、Amazon AthenaやDuckDBなどの既存分析ワークフローを再利用できます。

---

## 前提・背景

### 関連する最近の動向

- **Amazon S3 Vectors now supports server access logging - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/)

- **Logging with AWS CloudTrail for S3 Vectors**
  [詳細](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-logging.html)

- **S3 Vectors server access logging**
  [詳細](https://docs.aws.amazon.com/AmazonS3/...

---

## 変更内容・新機能

Amazon S3 Vectorsがサーバーアクセスログに対応し、ベクターバケットへのリクエストの詳細な記録を提供します。ベクターバケットおよびインデックスへのリクエスト（ベクターの書き込みやクエリを含む）を追跡し、セキュリティ監査、アクセス分析、コスト帰属を支援します。ベクターバケットでサーバーアクセスログを有効化すると、そのバケット内の全ベクターインデックスへのリクエストログが、同一アカウント・同一AWSリージョンの一般バケットに配信されます。各レコードにはリクエスター、オペレーション、ベクターバケット、ベクターインデックス、応答ステータス、リクエスト時間が含まれ、一般バケット向けS3サーバーアクセスログと同一の空白区切り形式を使用します。クエリリクエストのレコードには、クエリベクター、クエリテキスト、メタデータフィルター、ページネーショントークンの有無も記録されます。Amazon AthenaやDuckDBなど既存のクエリエンジンでS3 Vectorsログを分析できます。ログ配信は追加料金なしで、ログファイルのストレージ料金のみが発生します。AWS GovCloud (US) リ

---

## まとめ

- Amazon S3 Vectors now supports server access logging について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/)

### 関連情報

- [Amazon S3 Vectors now supports server access logging - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/)
- [Logging with AWS CloudTrail for S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-logging.html)
- [S3 Vectors server access logging](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-server-logs.html)
- [Amazon S3 Tables now support S3 server access logging](https://releases.fru.dev/releases/aws-s3-tables-2026-11-10-amazon-s3-tables-now-support-s3-server-access-logging)
- [S3 Server Access Logs guide](https://www.logeshwaran.org/2026/10/s3-server-access-logs.html)