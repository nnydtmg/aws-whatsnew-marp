---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Cost Categories が Amazon Bedrock の製品属性に対応

AWS Cost Categories now supports Amazon Bedrock product attributes

**What's New** | 2026-12-15T14:37:00

---

## 概要

- AWS Cost CategoriesがAmazon Bedrockの製品属性に対応し、財務チームはモデルやプロバイダーごとのコストをビジネスユニットへ配賦できるようになりました。
- コストカテゴリルールでモデル、モデルプロバイダー、推論タイプ、機能ごとにBedrockの支出を割り当てられ、Cost Explorer、Budgets、CURに反映されます。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Bedrock Cost by Team: AWS Methods and Athena SQL | Costory**
  [詳細](https://www.costory.io/blog/bedrock-cost-by-team)

- **AWS Cost Explorer, Budgets, and Dashboards now support Amazon Bedrock product attributes**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-bedrock-attributes-in-cost-explorer)

- **Bedrock Product Attributes in Cost Explorer, Decoded**
 ...

---

## 変更内容・新機能

- 新機能は、AWS Cost CategoriesがAmazon Bedrockの製品属性に対応し、モデル、モデルプロバイダー、推論タイプ、機能ごとにコストを割り当てられることです。
- 本アップデートは、各モデルやプロバイダーの支出を利用チームへ配賦したい財務チームに適しています。

---

## ユースケース

With this launch, finance teams can allocate spend on each model or provider to the teams using it. The attributes include model (such as Claude Sonnet 5), model provider (such as Anthropic), inference type (such as input tokens), and feature (such as batch inference). Rules can combine them with ac

---

## まとめ

- AWS Cost Categories now supports Amazon Bedrock product attributes について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cost-categories-amazon-bedrock/)

### 関連情報

- [Amazon Bedrock Cost by Team: AWS Methods and Athena SQL | Costory](https://www.costory.io/blog/bedrock-cost-by-team)
- [AWS Cost Explorer, Budgets, and Dashboards now support Amazon Bedrock product attributes](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-bedrock-attributes-in-cost-explorer)
- [Bedrock Product Attributes in Cost Explorer, Decoded](https://enkompass.net/2026/10/13/bedrock-product-attributes-cost-explorer-dimension-explained)
- [Cost Explorer の Amazon Bedrock product attributes でモデル別に集計してみた](https://dev.classmethod.jp/articles/bedrock-product-attributes-cost-explorer)
- [AWS Cost Explorer、Budgets、Dashboards が Amazon Bedrock の製品属性のサポートを開始](https://aws.amazon.com/jp/about-aws/whats-new/2026/10/aws-bedrock-attributes-in-cost-explorer)