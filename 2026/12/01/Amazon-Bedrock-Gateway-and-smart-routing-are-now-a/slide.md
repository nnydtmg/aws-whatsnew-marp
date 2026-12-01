---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Bedrock Gatewayとスマートルーティングがゲート付きプレビューで利用可能に

Amazon Bedrock Gateway and smart routing are now available in gated preview

**What's New** | 2026-12-01T08:00:00

---

## 概要

- Amazon Bedrock Gatewayとスマートルーティングがゲート付きプレビューとして提供されます。
- 組織はモデルアクセスと支出を管理し、品質を保ちながら推論コストを削減できます。
- Amazon Bedrock Gatewayはモデルアクセス制御・支出上限の適用・推論監視を行うフルマネージド機能です。
- スマートルーティングは各リクエストを最適なモデルへ送り、必要な知能に応じた料金とします。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Bedrock adds tools to control and lower AI costs**
  [詳細](https://www.aboutamazon.com/news/aws/amazon-bedrock-gateway-smart-routing-reduced-ai-costs)

- **Amazon Bedrock Gateway and smart routing are now available in gated preview**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)

---

## 変更内容・新機能

Amazon Bedrock Gatewayは、組織がAmazon Bedrockおよび対応する外部モデルプロバイダーにまたがるモデルアクセスの制御、支出上限の適用、推論の監視を行うフルマネージド機能です。OktaやMicrosoft Entra IDなどの身元提供者、またはIAMを接続し、アプリケーションやコーディングツールをゲートウェイに向けるだけで利用できます。ゲートウェイは各リクエストをAmazon Bedrockモデルまたは対応外部プロバイダーへ転送し、呼び出し元の人物・アプリと結びつけ、ユーザー・グループごとのモデルアクセス制御、日次・週次・月次の金額上限を適用します。上限達成時はモデルに到達する前にリクエストを停止します。管理者はモデル不可用時のフォールバックモデルも定義できます。1つのゲートウェイを複数AWSアカウントで共有できます。各リクエストは呼び出し元・モデル・コストとともにAmazon S3バケットへ記録され、Amazon CloudWatch、OpenTelemetry、AWS CloudTrailで可観測性を確保できます。インフラはAWSが管理し、Amazo

---

## 効果・メリット

- スマートルーティングは複雑タスクをフロンティアモデルへ、単純タスクを低コストモデルへ自動転送します。
- ルーティングルールの構築・保守は不要です。
- 既存コードのモデルIDをルーターIDに置き換えるだけで開始でき、シャドウモードで実トラフィック上の選択結果と予想削減額を確認してから切り替えられます。
- 初期結果では比較可能な品質を保ちつつ推論コストを40～50%削減できます。
- ゲート付きプレビューではAnthropicとOpenAIのモデルに対応します。

---

## まとめ

- Amazon Bedrock Gateway and smart routing are now available in gated preview について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)

### 関連情報

- [Amazon Bedrock adds tools to control and lower AI costs](https://www.aboutamazon.com/news/aws/amazon-bedrock-gateway-smart-routing-reduced-ai-costs)
- [Amazon Bedrock Gateway and smart routing are now available in gated preview](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)