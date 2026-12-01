---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Redshift向けDuckDB拡張が登場、ローカルSQLで大規模分析が可能に

Amazon Redshift extension for DuckDB brings warehouse scale to local SQL

**What's New** | 2026-12-01T13:00:00

---

## 概要

- Amazon Redshift向けDuckDB拡張機能により、ローカルのDuckDBからRedshift SQLを実行し、ローカルファイルと結合できるようになりました。
- 本機能は、DuckDBを利用するアナリストやAIエージェント、アプリケーションの皆様に適しています。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Redshift | MotherDuck**
  [詳細](https://motherduck.com/glossary/amazon-redshift)

- **Top 10 data warehouse platforms for 2026**
  [詳細](https://motherduck.com/learn/top-10-data-warehouse-platforms-2026)

---

## 変更内容・新機能

- 新機能は、ローカルのDuckDBセッションからAmazon Redshift SQLを実行できるオープンソースの拡張機能です。
- クエリ結果はDuckDBリレーションとして返され、同一ステートメント内でローカルのParquetやCSVと結合できます。
- プロビジョンドクラスターとRedshift Serverlessに対応し、Managed StorageやS3上のIcebergなどを直接照会できます。
- Redshift Serverlessでは、設定不要で数秒以内にSQLを実行できるexpress構成が新たに提供されます。
- 本アップデートは、DuckDBを利用するAIエージェント、アプリケーション、アナリストの皆様に適しています。
- データを移動せずに大規模クエリを実行したい方や、S3へエクスポートしてDuckDBで読んでいた方に有用です。
- Apache License 2.0で提供され、DuckDB v2.0.1に対応。macOS（Apple silicon / Intel）、Linux（x86_64 / ARM）、Windows（x86_64）で利用可能。


---

## まとめ

- Amazon Redshift extension for DuckDB brings warehouse scale to local SQL について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/)

### 関連情報

- [Amazon Redshift | MotherDuck](https://motherduck.com/glossary/amazon-redshift)
- [Top 10 data warehouse platforms for 2026](https://motherduck.com/learn/top-10-data-warehouse-platforms-2026)