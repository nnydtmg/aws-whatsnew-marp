---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Aurora がマルチテナント向けデータグループをプレビュー発表

Announcing data groups to simplify multi-tenancy in Amazon Aurora (Preview)

**What's New** | 2026-12-02T08:00:00

---

## 概要

- Amazon Aurora PostgreSQLのデータグループプレビューにより、マルチテナント開発者は共有クラスター上でテナントごとの暗号化・復元・移動を個別に行えるようになります。
- 専用クラスターと共有クラスターの利点を両立し、コスト効率と運用柔軟性が向上します。

---

## 前提・背景

### これまでの課題

Amazon Aurora PostgreSQL向けにデータグループのプレビューが発表されました。共有Auroraクラスター内で個々のテナントのデータを制御できるようになります。各テナントは独自のAWS KMSキーで暗号化できます。バックアップから独立して復元できます。アプリケーションを変更せずに数秒でクラスター間を移動できます。データサイズに関係なく移動できるため、急成長するテナントに専用クラスターを与えたり、使用率の低いクラスターを集約したり、noisy-neighbor問題を解消するために

---

### 関連する最近の動向

- **Amazon Aurora Previews Database Branching, Data Groups and S3 Tables Replication**
  [詳細](https://vinish.dev/am...

---

## 変更内容・新機能

Amazon Aurora PostgreSQL向けにデータグループのプレビューが発表されました。共有Auroraクラスター内で個々のテナントのデータを制御できるようになります。各テナントは独自のAWS KMSキーで暗号化できます。バックアップから独立して復元できます。アプリケーションを変更せずに数秒でクラスター間を移動できます。データサイズに関係なく移動できるため、急成長するテナントに専用クラスターを与えたり、使用率の低いクラスターを集約したり、noisy-neighbor問題を解消するためにテナントを再配置したりできます。人的ミスから復帰する場合など、クラスター全体を復元せず単一のデータグループだけを復元できます。Amazon Aurora PostgreSQL version 19 beta 4のAmazon RDS Database Preview環境（US East (Ohio)）で、Amazon RDSコンソール、AWS CLI、Amazon RDS APIから利用可能です。本更新はマルチテナントアプリケーションの開発者に適しており、コストと柔軟性の両立を求めるお客様にとっ

---

## 効果・メリット

- Amazon Aurora PostgreSQLのデータグループプレビューにより、マルチテナント開発者は共有クラスター上でテナントごとの暗号化・復元・移動を個別に行えるようになります。
- 専用クラスターと共有クラスターの利点を両立し、コスト効率と運用柔軟性が向上します。

---

## まとめ

- Announcing data groups to simplify multi-tenancy in Amazon Aurora (Preview) について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/)

### 関連情報

- [Amazon Aurora Previews Database Branching, Data Groups and S3 Tables Replication](https://vinish.dev/amazon-aurora-preview-branching-data-groups-s3-tables)
- [Announcing data groups to simplify multi-tenancy in Amazon Aurora (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups)
- [Announcing data groups to simplify multi-tenancy in Amazon Aurora](https://daily.dev/posts/announcing-data-groups-to-simplify-multi-tenancy-in-amazon-aurora-preview--rz9wztqq6)