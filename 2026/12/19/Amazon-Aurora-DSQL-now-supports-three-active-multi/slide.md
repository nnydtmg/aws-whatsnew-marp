---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Aurora DSQLが3アクティブのマルチリージョンクラスターピアリングをサポート

Amazon Aurora DSQL now supports three\-active multi\-Region cluster peering

**What's New** | 2026\-12\-18T19:32:00

---

## 概要

- Amazon Aurora DSQLは3つのアクティブなマルチリージョンクラスターピアリングを新たにサポートいたします。
- 各リージョンのアプリケーションが1つの強整合性データベースに対して読み書きを行えます。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Aurora DSQL now supports multi\-Region peering across continents \- AWS**
  Amazon Aurora DSQL now supports multi\-Region peering across continents Amazon Aurora DSQL now lets y...
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-dsql-intercontinental-multi-region-clusters)

- **Amazon Aurora DSQL now supports multi\-Region clusters in two additional regio...

---

## 変更内容・新機能

新機能は、Amazon Aurora DSQLにおける3つのアクティブなマルチリージョンクラスターピアリングのサポートです。3つのピアリングされた各リージョンは独自のエンドポイントとデータの完全なコピーを持ち、すべてのリージョンで読み書きが可能になります。本更新は、3つのリージョンで1つの強整合性データベースに読み書きを行うアプリケーションに適しております。

---

## まとめ

- Amazon Aurora DSQL now supports three\-active multi\-Region cluster peering について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/)

### 関連情報

- [Amazon Aurora DSQL now supports multi\-Region peering across continents \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-dsql-intercontinental-multi-region-clusters)
- [Amazon Aurora DSQL now supports multi\-Region clusters in two additional regions \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-expands-to-three-regions)
- [Aurora DSQL November 2026: cross\-continent clusters, PL/pgSQL, faster writes \- DEV Community](https://dev.to/damogallagher/aurora-dsql-november-2026-cross-continent-clusters-plpgsql-faster-writes-j5m)
- [Amazon Aurora DSQL now supports multi\-Region peering across continents \| The AWS News Feed](https://aws-news.com/article/2026-11-19-amazon-aurora-dsql-now-supports-multi-region-peering-across-continents)