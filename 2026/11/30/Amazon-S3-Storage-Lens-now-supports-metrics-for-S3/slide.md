---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon S3 Storage Lens が S3 Tables のメトリクスをサポート

Amazon S3 Storage Lens now supports metrics for S3 Tables

**What's New** | 2026-11-29T17:00:00

---

## 概要

- Amazon S3 Storage LensがS3 Tables向けメトリクスを提供し、完全マネージド型Apache Icebergテーブルのパフォーマンスとコスト最適化を支援します。
- カスタム分析ツールを構築せずに、個別テーブルから組織全体まで可視性を得られます。

---

## 前提・背景

### これまでの課題

Amazon S3 Storage Lens が S3 Tables のメトリクスをサポートするようになりました。完全マネージド型の Apache Iceberg テーブルのパフォーマンスとコストを、カスタム分析ツールなしで最適化できます。個別のテーブルから組織全体まで任意のレベルでメトリクスを表示できます。これまでテーブルワークロードの可視性を得るには、テーブルメタデータをスキャンし、バケットやアカウントをまたいでメトリクスを集計する独自インフラとパイプラインの構築・運用が必要でした。無料メト


---

## 変更内容・新機能

Amazon S3 Storage Lens が S3 Tables のメトリクスをサポートするようになりました。完全マネージド型の Apache Iceberg テーブルのパフォーマンスとコストを、カスタム分析ツールなしで最適化できます。個別のテーブルから組織全体まで任意のレベルでメトリクスを表示できます。これまでテーブルワークロードの可視性を得るには、テーブルメタデータをスキャンし、バケットやアカウントをまたいでメトリクスを集計する独自インフラとパイプラインの構築・運用が必要でした。無料メトリクスでテーブルのストレージレイアウトと成長を追跡し、注意が必要なテーブルを特定できます。オプションのアドバンストティアでは、メタデータ肥大化、不均一なパーティション、テーブルメンテナンス無効化などの深い洞察を得られます。S3 Tables メトリクスは AWS GovCloud (US) リージョンと中国リージョンを除くすべての AWS リージョンで利用可能です。この更新は S3 Tables を利用し、テーブルワークロードの可視性を求めるお客様に適しています。

---

## まとめ

- Amazon S3 Storage Lens now supports metrics for S3 Tables について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-storage-lens-supports-s3-tables-metrics/)
