---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon DynamoDB MRSCグローバルテーブルがデータ付き単一リージョンテーブルの変換に対応

Amazon DynamoDB global tables with multi-Region strong consistency now support converting single-Region tables with data

**What's New** | 2026-12-14T17:00:00

---

## 概要

- Amazon DynamoDBは、データを含む既存の単一リージョンテーブルを、マルチリージョン強整合性（MRSC）付きグローバルテーブルへ変換できるようになりました。
- 本機能は、リージョン間の強整合性と高可用性を必要とする既存アプリケーションに適しています。

---

## 前提・背景

### 関連する最近の動向

- **DynamoDB Global Tables × Multi-Region × Disaster Recovery (DR) Complete Guide (2026 Edition)**
  [詳細](https://tomodahinata.com/en/blog/dynamodb-global-tables-multi-region-disaster-recovery-guide)

- **DynamoDB strong multi-Region consistency reaches 15 Regions**
  [詳細](https://devnews.news/news/cloud/amazon-dynamodb-global-tables-with-multi-region-strong-consi)

- **AWS History ...

---

## 変更内容・新機能

- 新機能は、データを含む既存の単一リージョンテーブルを、マルチリージョン強整合性（MRSC）付きグローバルテーブルへ変換できる機能です。
- DynamoDBは既存データを新しいレプリカへコピーし、元のテーブルは読み取りと書き込みの提供を継続します。
- 置換テーブルの作成、データ移行パイプラインの構築、アプリケーショントラフィックの移動は不要です。
- 変換完了後は、リージョン間の強整合性読み取りと、確認済み書き込みに対するRPOゼロを提供します。
- 本アップデートは、ユーザープロファイル管理、在庫追跡、注文状態管理など、リージョン間で強整合性と高可用性を必要とするアプリケーションに適しています。
- 既存アプリケーションへMRSCを導入したいお客様にとって有益です。

---

## まとめ

- Amazon DynamoDB global tables with multi-Region strong consistency now support converting single-Region tables with data について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/dynamodb-mrsc-convert-tables-data/)

### 関連情報

- [DynamoDB Global Tables × Multi-Region × Disaster Recovery (DR) Complete Guide (2026 Edition)](https://tomodahinata.com/en/blog/dynamodb-global-tables-multi-region-disaster-recovery-guide)
- [DynamoDB strong multi-Region consistency reaches 15 Regions](https://devnews.news/news/cloud/amazon-dynamodb-global-tables-with-multi-region-strong-consi)
- [AWS History and Timeline regarding Amazon DynamoDB](https://hidekazu-konishi.com/entry/aws_history_and_timeline_amazon_dynamodb.html)
- [Amazon DynamoDB global tables with multi-Region strong consistency is now generally available](https://aws-news.com/article/2025-06-30-amazon-dynamodb-global-tables-with-multi-region-strong-consistency-is-now-generally-available)