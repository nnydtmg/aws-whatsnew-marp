---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Redshift Serverless でセットアップ不要の express 構成が利用可能に

Amazon Redshift Serverless now lets you run SQL within seconds with no setup

**What's New** | 2026-12-01T14:00:00

---

## 概要

- Amazon Redshift Serverlessに、セットアップ不要で約2秒でSQLを実行できるexpress構成が追加されました。
- AIエージェントやアナリストがデータレイクとデータウェアハウスへすぐにクエリできるようになります。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Redshift Serverless express configuration documentation**
  [詳細](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-express-configuration.html)

- **Amazon Redshift pricing**
  [詳細](https://aws.amazon.com/redshift/pricing/)

- **Amazon Redshift Data API**
  [詳細](https://docs.aws.amazon.com/redshift/latest/mgmt/data-api.html)

---

## 変更内容・新機能

Amazon Redshift Serverless に、コンピューティングやネットワーキングのセットアップなしで約2秒でSQLを実行できる express 構成体験が追加されました。サービス管理のリージョンエンドポイントを通じて、AWS Glue Data Catalog に登録されたデータをクエリできます。対象データは、Amazon Redshift federated permissions で登録された Redshift Managed Storage、Amazon S3 Tables、Apache Iceberg / Parquet / CSV / JSON などのオープンフォーマットの S3 データを含みます。クエリ実行中のみ課金され、エンドポイントがアイドルの間は料金が発生しません。Amazon Redshift Data API でSQLを実行する AI エージェントやアプリケーションに適しています。ビジネスアナリストやデータサイエンティストは Query Editor v2、Amazon SageMaker Unified Studio、AWS Quick、JDBC/

---

## まとめ

- Amazon Redshift Serverless now lets you run SQL within seconds with no setup について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/)

### 関連情報

- [Amazon Redshift Serverless express configuration documentation](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-express-configuration.html)
- [Amazon Redshift pricing](https://aws.amazon.com/redshift/pricing/)
- [Amazon Redshift Data API](https://docs.aws.amazon.com/redshift/latest/mgmt/data-api.html)
- [Amazon Redshift Query Editor v2](https://docs.aws.amazon.com/redshift/latest/mgmt/query-editor-v2.html)
- [Amazon S3 Tables](https://aws.amazon.com/s3/features/tables/)