# AWS Quick が組織全体のオブザーバビリティ向け利用状況データセットを提供開始

AWS Quick introduces usage datasets for organization-wide observability

**カテゴリ:** What's New
**公開日:** 2026-12-07T19:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-introduces-usage-datasets-organization-wide-observability/)

このページでは、AWS What's Newで発表された「AWS Quick introduces usage datasets for organization-wide observability」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Quickは、組織全体の導入状況とリソース消費を監視できる利用状況データセットを新たに提供します。本機能は、利用レポートやリソース計画、社内コスト配賦を行う管理者の皆様に適しています。オープンソースのセットアップスクリプトが利用ログをAmazon S3へ配信し、チャット活動・エージェント時間・フィードバック・インデックス利用の4つのデータセットと日次更新のスターターダッシュボードを作成します。Quick EnterpriseおよびProfessionalサブスクリプション向けです。

## このアップデートで何が変わったか

新機能は、組織全体のオブザーバビリティを実現するAWS Quickの利用状況データセットです。管理者は、利用者、デスクトップとウェブの利用比較、サービス別のエージェント時間、ユーザー評価を把握できます。オープンソースのセットアップスクリプトが利用ログをAmazon S3へ配信し、チャット活動・エージェント時間・フィードバック・インデックス利用の4つのデータセットと日次更新のスターターダッシュボードを作成します。追加スクリプトでKiroの活動とIAM Identity Centerの組織属性を拡張し、部門やコストセンター別に分析できます。データはデータセット所有者のみが閲覧可能で、授権されたユーザー・グループに共有するまでは他の利用者からは見えません。Quick EnterpriseおよびProfessionalサブスクリプション向けで、AWS Quickが利用可能なすべてのリージョンで利用できます。Amazon Athena、Amazon S3、Amazon CloudWatch Logs、SPICE容量には標準料金が適用されます。

## 対象ユーザー

AWS Quick now provides usage datasets that help administrators monitor adoption and resource consumption across their organization. With usage datasets, administrators can understand who uses Quick, how usage compares across desktop and web, how agent hours are consumed by service, and how users rat

## 詳細

AWS Quick now provides usage datasets that help administrators monitor adoption and resource consumption across their organization. With usage datasets, administrators can understand who uses Quick, how usage compares across desktop and web, how agent hours are consumed by service, and how users rate responses. This gives organizations the visibility they need for usage reporting, resource planning, and internal cost allocation.

A guided, open source setup script delivers Quick usage logs to an Amazon S3 bucket in the customer's AWS account. The script creates four Quick datasets for chat activity, agent hours, feedback, and index usage, and an optional starter dashboard with daily refresh. Administrators can ask questions about usage in natural language in Quick chat or explore the dashboard. Only the dataset owner can view the data until the datasets and dashboard are shared with authorized users and groups.

Additional setup scripts extend the datasets with Kiro per-user activity reports and organizational attributes from AWS IAM Identity Center. Organizations can view Quick and Kiro adoption together and analyze Quick usage by division, department, and cost center.

Usage datasets are available for Quick Enterprise and Professional subscriptions in all AWS Regions where AWS Quick is available. Standard charges apply for Amazon Athena, Amazon S3, Amazon CloudWatch Logs, and SPICE capacity.

新機能は、組織全体のオブザーバビリティを実現するAWS Quickの利用状況データセットです。管理者は、利用者、デスクトップとウェブの利用比較、サービス別のエージェント時間、ユーザー評価を把握できます。オープンソースのセットアップスクリプトが利用ログをAmazon S3へ配信し、チャット活動・エージェント時間・フィードバック・インデックス利用の4つのデータセットと日次更新のスターターダッシュボードを作成します。追加スクリプトでKiroの活動とIAM Identity Centerの組織属性を拡張し、部門やコストセンター別に分析できます。データはデータセット所有者のみが閲覧可能で、授権されたユーザー・グループに共有するまでは他の利用者からは見えません。Quick EnterpriseおよびProfessionalサブスクリプション向けで、AWS Quickが利用可能なすべてのリージョンで利用できます。Amazon Athena、Amazon S3、Amazon CloudWatch Logs、SPICE容量には標準料金が適用されます。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-introduces-usage-datasets-organization-wide-observability/)