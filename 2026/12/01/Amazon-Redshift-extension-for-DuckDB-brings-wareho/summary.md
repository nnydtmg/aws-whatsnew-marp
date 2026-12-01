# Amazon Redshift向けDuckDB拡張が登場、ローカルSQLで大規模分析が可能に

Amazon Redshift extension for DuckDB brings warehouse scale to local SQL

**カテゴリ:** What's New
**公開日:** 2026-12-01T13:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/)

このページでは、AWS What's Newで発表された「Amazon Redshift extension for DuckDB brings warehouse scale to local SQL」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Redshift向けDuckDB拡張機能により、ローカルのDuckDBからRedshift SQLを実行し、ローカルファイルと結合できるようになりました。本機能は、DuckDBを利用するアナリストやAIエージェント、アプリケーションの皆様に適しています。

## このアップデートで何が変わったか

- 新機能は、ローカルのDuckDBセッションからAmazon Redshift SQLを実行できるオープンソースの拡張機能です。
- クエリ結果はDuckDBリレーションとして返され、同一ステートメント内でローカルのParquetやCSVと結合できます。
- プロビジョンドクラスターとRedshift Serverlessに対応し、Managed StorageやS3上のIcebergなどを直接照会できます。
- Redshift Serverlessでは、設定不要で数秒以内にSQLを実行できるexpress構成が新たに提供されます。
- 本アップデートは、DuckDBを利用するAIエージェント、アプリケーション、アナリストの皆様に適しています。
- データを移動せずに大規模クエリを実行したい方や、S3へエクスポートしてDuckDBで読んでいた方に有用です。
- Apache License 2.0で提供され、DuckDB v2.0.1に対応。macOS（Apple silicon / Intel）、Linux（x86_64 / ARM）、Windows（x86_64）で利用可能。


## 対象ユーザー

Amazon Redshift向けDuckDB拡張機能により、ローカルのDuckDBからRedshift SQLを実行し、ローカルファイルと結合できるようになりました。本機能は、DuckDBを利用するアナリストやAIエージェント、アプリケーションの皆様に適しています。

## 詳細

- 新機能は、ローカルのDuckDBセッションからAmazon Redshift SQLを実行できるオープンソースの拡張機能です。
- クエリ結果はDuckDBリレーションとして返され、同一ステートメント内でローカルのParquetやCSVと結合できます。
- プロビジョンドクラスターとRedshift Serverlessに対応し、Managed StorageやS3上のIcebergなどを直接照会できます。
- Redshift Serverlessでは、設定不要で数秒以内にSQLを実行できるexpress構成が新たに提供されます。
- 本アップデートは、DuckDBを利用するAIエージェント、アプリケーション、アナリストの皆様に適しています。
- データを移動せずに大規模クエリを実行したい方や、S3へエクスポートしてDuckDBで読んでいた方に有用です。
- Apache License 2.0で提供され、DuckDB v2.0.1に対応。macOS（Apple silicon / Intel）、Linux（x86_64 / ARM）、Windows（x86_64）で利用可能。
- Amazon Redshiftが利用可能なすべてのAWS商用リージョンで動作。
- 開始方法: DuckDBでaws.amazon.com拡張リポジトリを登録し、LOAD redshift FROM aws.amazon.com を実行。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/)