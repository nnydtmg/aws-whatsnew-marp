---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Quick が組織全体のオブザーバビリティ向け利用状況データセットを提供開始

AWS Quick introduces usage datasets for organization-wide observability

**What's New** | 2026-12-07T19:00:00

---

## 概要

- AWS Quickは、組織全体の導入状況とリソース消費を監視できる利用状況データセットを新たに提供します。
- 本機能は、利用レポートやリソース計画、社内コスト配賦を行う管理者の皆様に適しています。
- オープンソースのセットアップスクリプトが利用ログをAmazon S3へ配信し、チャット活動・エージェント時間・フィードバック・インデックス利用の4つのデータセットと日次更新のスターターダッシュボードを作成します。
- Quick EnterpriseおよびProfessionalサブスクリプ...

---

## 前提・背景

### 関連する最近の動向

- **Monitor AWS Kiro Usage: Quick Datasets Guide**
  [詳細](https://www.explainx.ai/blog/aws-quick-kiro-usage-datasets-organizations-december-2026)

- **Monitor AWS Quick and Kiro usage and adoption across your organization**
  [詳細](https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization)

- **Build an enterprise observabili...

---

## 変更内容・新機能

新機能は、組織全体のオブザーバビリティを実現するAWS Quickの利用状況データセットです。管理者は、利用者、デスクトップとウェブの利用比較、サービス別のエージェント時間、ユーザー評価を把握できます。オープンソースのセットアップスクリプトが利用ログをAmazon S3へ配信し、チャット活動・エージェント時間・フィードバック・インデックス利用の4つのデータセットと日次更新のスターターダッシュボードを作成します。追加スクリプトでKiroの活動とIAM Identity Centerの組織属性を拡張し、部門やコストセンター別に分析できます。データはデータセット所有者のみが閲覧可能で、授権されたユーザー・グループに共有するまでは他の利用者からは見えません。Quick EnterpriseおよびProfessionalサブスクリプション向けで、AWS Quickが利用可能なすべてのリージョンで利用できます。Amazon Athena、Amazon S3、Amazon CloudWatch Logs、SPICE容量には標準料金が適用されます。

---

## まとめ

- AWS Quick introduces usage datasets for organization-wide observability について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-introduces-usage-datasets-organization-wide-observability/)

### 関連情報

- [Monitor AWS Kiro Usage: Quick Datasets Guide](https://www.explainx.ai/blog/aws-quick-kiro-usage-datasets-organizations-december-2026)
- [Monitor AWS Quick and Kiro usage and adoption across your organization](https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization)
- [Build an enterprise observability solution for AWS Quick](https://aws.amazon.com/blogs/machine-learning/build-an-enterprise-observability-solution-for-amazon-quick)