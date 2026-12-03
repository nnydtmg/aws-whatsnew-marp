# Amazon Aurora がマルチテナント向けデータグループをプレビュー発表

Announcing data groups to simplify multi-tenancy in Amazon Aurora (Preview)

**カテゴリ:** What's New
**公開日:** 2026-12-02T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/)

このページでは、AWS What's Newで発表された「Announcing data groups to simplify multi-tenancy in Amazon Aurora (Preview)」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Aurora PostgreSQLのデータグループプレビューにより、マルチテナント開発者は共有クラスター上でテナントごとの暗号化・復元・移動を個別に行えるようになります。専用クラスターと共有クラスターの利点を両立し、コスト効率と運用柔軟性が向上します。

## このアップデートで何が変わったか

Amazon Aurora PostgreSQL向けにデータグループのプレビューが発表されました。共有Auroraクラスター内で個々のテナントのデータを制御できるようになります。各テナントは独自のAWS KMSキーで暗号化できます。バックアップから独立して復元できます。アプリケーションを変更せずに数秒でクラスター間を移動できます。データサイズに関係なく移動できるため、急成長するテナントに専用クラスターを与えたり、使用率の低いクラスターを集約したり、noisy-neighbor問題を解消するためにテナントを再配置したりできます。人的ミスから復帰する場合など、クラスター全体を復元せず単一のデータグループだけを復元できます。Amazon Aurora PostgreSQL version 19 beta 4のAmazon RDS Database Preview環境（US East (Ohio)）で、Amazon RDSコンソール、AWS CLI、Amazon RDS APIから利用可能です。本更新はマルチテナントアプリケーションの開発者に適しており、コストと柔軟性の両立を求めるお客様にとっ

## 対象ユーザー

Amazon Aurora PostgreSQL向けにデータグループのプレビューが発表されました。共有Auroraクラスター内で個々のテナントのデータを制御できるようになります。各テナントは独自のAWS KMSキーで暗号化できます。バックアップから独立して復元できます。アプリケーションを変更せずに数秒でクラスター間を移動できます。データサイズに関係なく移動できるため、急成長するテナントに専用クラスターを与えたり、使用率の低いクラスターを集約したり、noisy-neighbor問題を解消するためにテナントを再配置したりできます。人的ミスから復帰する場合など、クラスター全体を復元せず単一のデータグ

## 詳細

Amazon Aurora PostgreSQL向けにデータグループのプレビューが発表されました。共有Auroraクラスター内で個々のテナントのデータを制御できるようになります。各テナントは独自のAWS KMSキーで暗号化できます。バックアップから独立して復元できます。アプリケーションを変更せずに数秒でクラスター間を移動できます。データサイズに関係なく移動できるため、急成長するテナントに専用クラスターを与えたり、使用率の低いクラスターを集約したり、noisy-neighbor問題を解消するためにテナントを再配置したりできます。人的ミスから復帰する場合など、クラスター全体を復元せず単一のデータグループだけを復元できます。Amazon Aurora PostgreSQL version 19 beta 4のAmazon RDS Database Preview環境（US East (Ohio)）で、Amazon RDSコンソール、AWS CLI、Amazon RDS APIから利用可能です。本更新はマルチテナントアプリケーションの開発者に適しており、コストと柔軟性の両立を求めるお客様にとって有益です。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/)