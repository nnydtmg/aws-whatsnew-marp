# Amazon Connect Customer の Agentic CX Designer 向け Terraform プロバイダーを公開

AWS publishes an open-source Terraform provider for agentic CX designer

**カテゴリ:** What's New
**公開日:** 2026-11-29T18:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-connect-customer-acxd-terraform-provider/)

このページでは、AWS What's Newで発表された「AWS publishes an open-source Terraform provider for agentic CX designer」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWSはAmazon Connect Customerのエージェント型CXデザイナー向けオープンソースTerraformプロバイダーを公開しました。本アップデートは、会話型アプリケーションをコードとして管理したいエンジニアリングおよびDevOpsチームに適しております。Terraformプロバイダーにより、フローやナレッジベースなど21種類のリソースをコードとして定義・管理できます。すべてのリソースはインポートに対応し、プラン時およびビルド時の参照検証も利用できます。

## このアップデートで何が変わったか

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

## 対象ユーザー

AWS has published an open-source Terraform provider for agentic CX designer in Amazon Connect Customer. A Terraform provider connects Terraform to a service, allowing you to define and manage agentic CX designer resources as code. You can now version, review, and deploy these applications with the s

## 活用シーン

You can use the provider in any AWS Region where agentic CX designer is available. This is a community-supported open-source project available under the Apache 2.0 license. To learn more, including installation instructions and complete examples, visit the terraform-provider-acxd repository on GitHu

## 詳細

AWS has published an open-source Terraform provider for agentic CX designer in Amazon Connect Customer. A Terraform provider connects Terraform to a service, allowing you to define and manage agentic CX designer resources as code. You can now version, review, and deploy these applications with the same version control and change review processes your engineering and DevOps teams use for the rest of your infrastructure.

With this launch, you can define flows, data requests, slot types, knowledge bases, guardrails, roles, builds, and deployments across 21 resource types. Every resource supports import, so you can bring applications built in the console under Terraform management without rebuilding them. You can review changes before they are applied and promote the same conversational application from development to production using the same configuration. The provider also validates references at plan and build time, so a flow that points to a missing variable or data request is caught before deployment.

You can use the provider in any AWS Region where agentic CX designer is available. This is a community-supported open-source project available under the Apache 2.0 license. To learn more, including installation instructions and complete examples, visit the terraform-provider-acxd repository on GitHub.

詳細:
- AWSはAmazon Connect Customerのエージェント型CXデザイナー向けオープンソースTerraformプロバイダーを公開しました。
- 本プロバイダーにより、フローやナレッジベースなど21種類のリソースをコードとして定義および管理できます。
- 対象リソース: フロー、データリクエスト、スロットタイプ、ナレッジベース、ガードレール、ロール、ビルド、デプロイなど21種類。
- すべてのリソースはインポートに対応し、コンソールで作成済みのアプリを再構築せずにTerraform管理下に移行できます。
- プラン時およびビルド時の参照検証により、缺落変数やデータリクエストへの参照をデプロイ前に検知できます。
- 同じ設定で開発環境から生産環境へ会話型アプリケーションをプロモート可能です。
- Agentic CX Designerが利用可能なすべてのAWSリージョンで使用可能。
- Apache 2.0ライセンスのコミュニティサポート型オープンソースプロジェクト。
- GitHub: https://github.com/amazon-connect/terraform-provider-acxd

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-connect-customer-acxd-terraform-provider/)