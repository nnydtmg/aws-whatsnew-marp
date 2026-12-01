# Amazon Redshift Serverless でセットアップ不要の express 構成が利用可能に

Amazon Redshift Serverless now lets you run SQL within seconds with no setup

**カテゴリ:** What's New
**公開日:** 2026-12-01T14:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/)

このページでは、AWS What's Newで発表された「Amazon Redshift Serverless now lets you run SQL within seconds with no setup」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Redshift Serverlessに、セットアップ不要で約2秒でSQLを実行できるexpress構成が追加されました。AIエージェントやアナリストがデータレイクとデータウェアハウスへすぐにクエリできるようになります。

## このアップデートで何が変わったか

Amazon Redshift Serverless に、コンピューティングやネットワーキングのセットアップなしで約2秒でSQLを実行できる express 構成体験が追加されました。サービス管理のリージョンエンドポイントを通じて、AWS Glue Data Catalog に登録されたデータをクエリできます。対象データは、Amazon Redshift federated permissions で登録された Redshift Managed Storage、Amazon S3 Tables、Apache Iceberg / Parquet / CSV / JSON などのオープンフォーマットの S3 データを含みます。クエリ実行中のみ課金され、エンドポイントがアイドルの間は料金が発生しません。Amazon Redshift Data API でSQLを実行する AI エージェントやアプリケーションに適しています。ビジネスアナリストやデータサイエンティストは Query Editor v2、Amazon SageMaker Unified Studio、AWS Quick、JDBC/

## 対象ユーザー

Amazon Redshift Serverless に、コンピューティングやネットワーキングのセットアップなしで約2秒でSQLを実行できる express 構成体験が追加されました。サービス管理のリージョンエンドポイントを通じて、AWS Glue Data Catalog に登録されたデータをクエリできます。対象データは、Amazon Redshift federated permissions で登録された Redshift Managed Storage、Amazon S3 Tables、Apache Iceberg / Parquet / CSV / JSON などのオープンフォーマッ

## 詳細

Amazon Redshift Serverless に、コンピューティングやネットワーキングのセットアップなしで約2秒でSQLを実行できる express 構成体験が追加されました。サービス管理のリージョンエンドポイントを通じて、AWS Glue Data Catalog に登録されたデータをクエリできます。対象データは、Amazon Redshift federated permissions で登録された Redshift Managed Storage、Amazon S3 Tables、Apache Iceberg / Parquet / CSV / JSON などのオープンフォーマットの S3 データを含みます。クエリ実行中のみ課金され、エンドポイントがアイドルの間は料金が発生しません。Amazon Redshift Data API でSQLを実行する AI エージェントやアプリケーションに適しています。ビジネスアナリストやデータサイエンティストは Query Editor v2、Amazon SageMaker Unified Studio、AWS Quick、JDBC/ODBC/Python コネクタから迅速にクエリできます。既存の Amazon Redshift Serverless と同じクエリエンジン・SQL方言を使用し、データレイクとデータウェアハウスへ数秒でアクセスできます。Amazon Redshift Serverless が利用可能なすべての AWS 商用リージョンで利用可能で、料金は Amazon Redshift Serverless と同じです。始めるには Query Editor v2 で Redshift Serverless (SQL) をコンピュートに選択してクエリを実行します。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/)