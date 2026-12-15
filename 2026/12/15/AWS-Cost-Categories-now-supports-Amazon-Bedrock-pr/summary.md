# AWS Cost Categories が Amazon Bedrock の製品属性に対応

AWS Cost Categories now supports Amazon Bedrock product attributes

**カテゴリ:** What's New
**公開日:** 2026-12-15T14:37:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cost-categories-amazon-bedrock/)

このページでは、AWS What's Newで発表された「AWS Cost Categories now supports Amazon Bedrock product attributes」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Cost CategoriesがAmazon Bedrockの製品属性に対応し、財務チームはモデルやプロバイダーごとのコストをビジネスユニットへ配賦できるようになりました。コストカテゴリルールでモデル、モデルプロバイダー、推論タイプ、機能ごとにBedrockの支出を割り当てられ、Cost Explorer、Budgets、CURに反映されます。

## このアップデートで何が変わったか

- 新機能は、AWS Cost CategoriesがAmazon Bedrockの製品属性に対応し、モデル、モデルプロバイダー、推論タイプ、機能ごとにコストを割り当てられることです。
- 本アップデートは、各モデルやプロバイダーの支出を利用チームへ配賦したい財務チームに適しています。

## 活用シーン

With this launch, finance teams can allocate spend on each model or provider to the teams using it. The attributes include model (such as Claude Sonnet 5), model provider (such as Anthropic), inference type (such as input tokens), and feature (such as batch inference). Rules can combine them with ac

## 詳細

AWS Cost Categories now supports Amazon Bedrock product attributes in cost category rules, so you can assign Bedrock costs by model, model provider, inference type, and feature. These are the same attributes available in AWS Cost Explorer, AWS Budgets, and AWS Cost Management Dashboards. Rules that use them map Bedrock spend to your business units, with results in Cost Explorer, Budgets, and the AWS Cost and Usage Report (CUR).

With this launch, finance teams can allocate spend on each model or provider to the teams using it. The attributes include model (such as Claude Sonnet 5), model provider (such as Anthropic), inference type (such as input tokens), and feature (such as batch inference). Rules can combine them with accounts, cost allocation tags, and other dimensions, and support Is, Is not, Contains, Starts with, and Ends with, so Model Contains Claude covers all Claude models. Rules also add a Service dimension with the service names shown in Cost Explorer, and the existing dimension is renamed Service code.

Amazon Bedrock product attributes and the Service dimension in AWS Cost Categories are available today at no additional charge in all AWS Regions, excluding the AWS GovCloud (US) Regions and the China (Beijing) and China (Ningxia) Regions.

- 新機能は、AWS Cost CategoriesがAmazon Bedrockの製品属性に対応し、モデル、モデルプロバイダー、推論タイプ、機能ごとにコストを割り当てられることです。
- 本アップデートは、各モデルやプロバイダーの支出を利用チームへ配賦したい財務チームに適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cost-categories-amazon-bedrock/)