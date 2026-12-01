# Amazon Bedrock Gatewayとスマートルーティングがゲート付きプレビューで利用可能に

Amazon Bedrock Gateway and smart routing are now available in gated preview

**カテゴリ:** What's New
**公開日:** 2026-12-01T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)

このページでは、AWS What's Newで発表された「Amazon Bedrock Gateway and smart routing are now available in gated preview」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Bedrock Gatewayとスマートルーティングがゲート付きプレビューとして提供されます。組織はモデルアクセスと支出を管理し、品質を保ちながら推論コストを削減できます。Amazon Bedrock Gatewayはモデルアクセス制御・支出上限の適用・推論監視を行うフルマネージド機能です。スマートルーティングは各リクエストを最適なモデルへ送り、必要な知能に応じた料金とします。初期結果では、常に最高性能モデルを使う場合と比べて比較可能な品質を保ちつつ推論コストを40～50%削減できることが示されています。

## このアップデートで何が変わったか

Amazon Bedrock Gatewayは、組織がAmazon Bedrockおよび対応する外部モデルプロバイダーにまたがるモデルアクセスの制御、支出上限の適用、推論の監視を行うフルマネージド機能です。OktaやMicrosoft Entra IDなどの身元提供者、またはIAMを接続し、アプリケーションやコーディングツールをゲートウェイに向けるだけで利用できます。ゲートウェイは各リクエストをAmazon Bedrockモデルまたは対応外部プロバイダーへ転送し、呼び出し元の人物・アプリと結びつけ、ユーザー・グループごとのモデルアクセス制御、日次・週次・月次の金額上限を適用します。上限達成時はモデルに到達する前にリクエストを停止します。管理者はモデル不可用時のフォールバックモデルも定義できます。1つのゲートウェイを複数AWSアカウントで共有できます。各リクエストは呼び出し元・モデル・コストとともにAmazon S3バケットへ記録され、Amazon CloudWatch、OpenTelemetry、AWS CloudTrailで可観測性を確保できます。インフラはAWSが管理し、Amazo

## 対象ユーザー

Amazon Bedrock Gatewayは、組織がAmazon Bedrockおよび対応する外部モデルプロバイダーにまたがるモデルアクセスの制御、支出上限の適用、推論の監視を行うフルマネージド機能です。OktaやMicrosoft Entra IDなどの身元提供者、またはIAMを接続し、アプリケーションやコーディングツールをゲートウェイに向けるだけで利用できます。ゲートウェイは各リクエストをAmazon Bedrockモデルまたは対応外部プロバイダーへ転送し、呼び出し元の人物・アプリと結びつけ、ユーザー・グループごとのモデルアクセス制御、日次・週次・月次の金額上限を適用します。上限達成時は

## 詳細

Amazon Bedrock Gatewayは、組織がAmazon Bedrockおよび対応する外部モデルプロバイダーにまたがるモデルアクセスの制御、支出上限の適用、推論の監視を行うフルマネージド機能です。OktaやMicrosoft Entra IDなどの身元提供者、またはIAMを接続し、アプリケーションやコーディングツールをゲートウェイに向けるだけで利用できます。ゲートウェイは各リクエストをAmazon Bedrockモデルまたは対応外部プロバイダーへ転送し、呼び出し元の人物・アプリと結びつけ、ユーザー・グループごとのモデルアクセス制御、日次・週次・月次の金額上限を適用します。上限達成時はモデルに到達する前にリクエストを停止します。管理者はモデル不可用時のフォールバックモデルも定義できます。1つのゲートウェイを複数AWSアカウントで共有できます。各リクエストは呼び出し元・モデル・コストとともにAmazon S3バケットへ記録され、Amazon CloudWatch、OpenTelemetry、AWS CloudTrailで可観測性を確保できます。インフラはAWSが管理し、Amazon BedrockモデルではプロンプトはAWS内に留まります。

スマートルーティングは複雑タスクをフロンティアモデルへ、単純タスクを低コストモデルへ自動転送します。ルーティングルールの構築・保守は不要です。既存コードのモデルIDをルーターIDに置き換えるだけで開始でき、シャドウモードで実トラフィック上の選択結果と予想削減額を確認してから切り替えられます。初期結果では比較可能な品質を保ちつつ推論コストを40～50%削減できます。ゲート付きプレビューではAnthropicとOpenAIのモデルに対応します。選定顧客向けプレビューとして提供されています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)