---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Athena が DuckDB を搭載、プレビューで利用可能に

Amazon Athena powered by DuckDB, now available in preview

**What's New** | 2026-12-01T14:59:00

---

## 概要

- DuckDBを搭載したAmazon Athenaがプレビューで提供されます。
- 大規模データの高速化とコスト削減に加え、AIエージェントやデータエンジニアに適した連携機能が追加されました。

---

## 前提・背景

### 関連する最近の動向

- **AWS doubles down on DuckDB for data analytics**
  [詳細](https://siliconangle.com/2026/12/01/aws-doubles-down-on-duckdb-for-data-analytics)

- **Amazon Athena on DuckDB: faster, cheaper queries for the agentic era**
  [詳細](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries)

- **DuckDB Scales and DuckDB in Amazon Athena**
  [詳細](https://duckdb.org/2...

---

## 変更内容・新機能

- 新機能は、DuckDBを搭載したAmazon Athenaのプレビュー提供です。
- DuckDBの速度とシンプルさを、Athenaのサーバーレスでフルマネージドなクエリサービスにもたらします。
- 大規模データセットでは、Athenaバージョン3と比較してクエリが最大2倍高速になり、コストが最大50パーセント削減されます。
- 単一クエリを多数のノードに分散し、数十テラバイトのデータで数秒で結果を返します。
- Apache ArrowのストリーミングAPIとADBCドライバーにより、結果をデータサイエンスツールへ直接ストリーミングできます。
- ラップトップ上のDuckDBでSQLを構築し、スケール時にAthenaで実行できる拡張機能が追加されました。
- Apache Iceberg v3テーブルのサポートが追加されました。
- 本アップデートは、多数の探索的クエリを実行するAIエージェントに適しています。
- 結果をデータサイエンスツールへ直接取り込みたいエージェントやアプリケーションに適しています。
- ローカルで変換を試作し、Athenaへデプロイしたいデータエンジニア

---

## 効果・メリット

- - 新機能は、DuckDBを搭載したAmazon Athenaのプレビュー提供です。
- - DuckDBの速度とシンプルさを、Athenaのサーバーレスでフルマネージドなクエリサービスにもたらします。
- - 大規模データセットでは、Athenaバージョン3と比較してクエリが最大2倍高速になり、コストが最大50パーセント削減されます。

---

## まとめ

- Amazon Athena powered by DuckDB, now available in preview について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb)

### 関連情報

- [AWS doubles down on DuckDB for data analytics](https://siliconangle.com/2026/12/01/aws-doubles-down-on-duckdb-for-data-analytics)
- [Amazon Athena on DuckDB: faster, cheaper queries for the agentic era](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries)
- [DuckDB Scales and DuckDB in Amazon Athena](https://duckdb.org/2026/12/01/duckdb-scales)