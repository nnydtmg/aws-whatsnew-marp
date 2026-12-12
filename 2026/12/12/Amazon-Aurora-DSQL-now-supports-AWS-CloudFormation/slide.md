---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Aurora DSQLがCDCストリームのAWS CloudFormationに対応

Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams

**What's New** | 2026-12-11T16:56:00

---

## 概要

- Amazon Aurora DSQLはCDCストリームのCloudFormation管理に対応し、クラスターと同じスタックでコードとして運用できるようになりました。
- 本アップデートは、Infrastructure as CodeでCDCを管理したいお客様やマルチリージョンクラスターをご利用のお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **Getting started with Change Data Capture in Amazon Aurora DSQL | AWS Database Blog**
  [詳細](https://aws.amazon.com/blogs/database/getting-started-with-change-data-capture-in-amazon-aurora-dsql)

- **Accelerating Innovation with Amazon Aurora DSQL | AWS Builder Center**
  [詳細](https://builder.aws.com/content/3DidStwHpZde7oq9bBBALZyBGc1/accelerating-innovation-with-amazon-aurora-d...

---

## 変更内容・新機能

-新機能は、Amazon Aurora DSQLがCDCストリーム向けのAWS CloudFormationに対応したことです。
- AWS::DSQL::Streamリソースにより、CDCストリームをクラスターやKinesisターゲットと同じスタックでコードとして管理できます。
- CDCストリームは、コミットされた変更を1行ごとのJSONレコードとしてアカウント内のKinesisデータストリームへ配信します。
- テンプレートからストリームのARNとIDを他のリソースやスタック出力へ渡せます。
- ストリームのタグはインプレースで更新でき、マルチリージョンクラスターではいずれか1つのリージョンの単一ストリームが全リージョンの変更をキャプチャします。
- 本アップデートは、Aurora DSQLのCDCストリームをコードとして管理したいお客様に適しています。
- マルチリージョンクラスターで変更データキャプチャを運用されるお客様にも有用です。

---

## まとめ

- Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/)

### 関連情報

- [Getting started with Change Data Capture in Amazon Aurora DSQL | AWS Database Blog](https://aws.amazon.com/blogs/database/getting-started-with-change-data-capture-in-amazon-aurora-dsql)
- [Accelerating Innovation with Amazon Aurora DSQL | AWS Builder Center](https://builder.aws.com/content/3DidStwHpZde7oq9bBBALZyBGc1/accelerating-innovation-with-amazon-aurora-dsql)
- [Amazon Aurora DSQL 変更データキャプチャ（CDC）機能が全面提供](https://aws.amazon.com/cn/about-aws/whats-new/2026/07/amazon-aurora-dsql-cdc-ga)
- [Getting started with CDC streams - Amazon Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/cdc-setup.html)
- [Amazon Aurora DSQL now supports change data capture (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/05/amazon-aurora-dsql-change-data-capture-preview)