---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Connect Customer の Agentic CX Designer 向け Terraform プロバイダーを公開

AWS publishes an open-source Terraform provider for agentic CX designer

**What's New** | 2026-11-29T18:00:00

---

## 概要

- AWSはAmazon Connect Customerのエージェント型CXデザイナー向けオープンソースTerraformプロバイダーを公開しました。
- 本アップデートは、会話型アプリケーションをコードとして管理したいエンジニアリングおよびDevOpsチームに適しております。
- Terraformプロバイダーにより、フローやナレッジベースなど21種類のリソースをコードとして定義・管理できます。
- すべてのリソースはインポートに対応し、プラン時およびビルド時の参照検証も利用できます。

---

## 前提・背景

### 関連する最近の動向

- **ACXD: What It Is, How It Works & Everything to Know (2026)**
  [詳細](https://ivr-expert.com/blog/acxd)

- **Build, Test, Optimize: Exploring Amazon Connect Customer Agentic CX Designer (ACXD)**
  [詳細](https://dev.to/omayrashraf/build-test-optimize-exploring-amazon-connect-customer-agentic-cx-designer-acxd-46c8)

- **Amazon Connect Customer announces general availability of agenti...

---

## 変更内容・新機能

詳細:
- AWSはAmazon Connect Customerのエージェント型CXデザイナー向けオープンソースTerraformプロバイダーを公開しました。
- 本プロバイダーにより、フローやナレッジベースなど21種類のリソースをコードとして定義および管理できます。
- 対象リソース: フロー、データリクエスト、スロットタイプ、ナレッジベース、ガードレール、ロール、ビルド、デプロイなど21種類。
- すべてのリソースはインポートに対応し、コンソールで作成済みのアプリを再構築せずにTerraform管理下に移行できます。
- プラン時およびビルド時の参照検証により、缺落変数やデータリクエストへの参照をデプロイ前に検知できます。
- 同じ設定で開発環境から生産環境へ会話型アプリケーションをプロモート可能です。
- Agentic CX Designerが利用可能なすべてのAWSリージョンで使用可能。
- Apache 2.0ライセンスのコミュニティサポート型オープンソースプロジェクト。
- GitHub: https://github.com/amazon-connect/terraf

---

## ユースケース

You can use the provider in any AWS Region where agentic CX designer is available. This is a community-supported open-source project available under the Apache 2.0 license. To learn more, including installation instructions and complete examples, visit the terraform-provider-acxd repository on GitHu

---

## まとめ

- AWS publishes an open-source Terraform provider for agentic CX designer について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-connect-customer-acxd-terraform-provider/)

### 関連情報

- [ACXD: What It Is, How It Works & Everything to Know (2026)](https://ivr-expert.com/blog/acxd)
- [Build, Test, Optimize: Exploring Amazon Connect Customer Agentic CX Designer (ACXD)](https://dev.to/omayrashraf/build-test-optimize-exploring-amazon-connect-customer-agentic-cx-designer-acxd-46c8)
- [Amazon Connect Customer announces general availability of agentic CX designer](https://aws-news.com/article/2026-09-02-amazon-connect-customer-announces-general-availability-of-agentic-cx-designer)
- [terraform-provider-acxd](https://github.com/amazon-connect/terraform-provider-acxd)