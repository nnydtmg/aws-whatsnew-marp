---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS AI FactoriesがAnthropicとOpenAIモデルをオンプレミスで提供

AWS AI Factories now bring Anthropic and OpenAI models to customers’ own data centers

**What's New** | 2026-12-02T08:00:00

---

## 概要

- AWS AI Factoriesは、Anthropic ClaudeおよびOpenAIモデルをAmazon Bedrock経由でお客様のデータセンターにてご提供いたします。
- 推論はお客様自身のデータセンターで実行され、使い慣れたAmazon Bedrock APIで高度なAIアプリケーションを構築できます。
- AWS Nitro Systemのゼロオペレーターアクセスにより、厳格なセキュリティおよびデータ主権の要件を満たせます。

---

## 前提・背景

### 関連する最近の動向

- **OpenAI on Amazon Bedrock and On-Premises: Security Guide**
  [詳細](https://porteden.com/blog/openai-on-amazon-bedrock)

- **Claude On-Premises AWS: AI Factories Explained**
  [詳細](https://explainx.ai/blog/aws-claude-on-premises-ai-factories-bedrock-december-2026)

- **AWS and Anthropic bring Claude on-premises via AI Factories**
  [詳細](https://www.aboutamazon.com/news/aws/aws-ant...

---

## 変更内容・新機能

AWS AI Factoriesは、Amazon Bedrockを通じてAnthropic ClaudeおよびOpenAIモデルをお客様のデータセンター内で提供するようになりました。推論（プロンプトと完成）はお客様自身のデータセンターのセキュリティ周辺内で実行され、使い慣れたAmazon Bedrock APIで高度な推論・エージェント・コーディング・エンタープライズAIアプリケーションを構築できます。お客様が物理スペースと電源を提供し、AWSがAIアクセラレーター（AWS TrainiumおよびNVIDIA GPU）、高性能ネットワーク、計算、ストレージ、広範囲なAWSサービスを専用・完全管理型でデプロイ・運用します。AWS Nitro System（Nitro v7）はゼロオペレーターアクセスを提供し、AWSオペレーターやモデル提供者による機密データへのアクセスを防止するよう設計されています。お客様データはモデル訓練に使用されません。ClaudeはOpus、Sonnet、Haiku、FableなどをAmazon Bedrock経由で利用可能です。モデルの利用可能性は地域によって異な

---

## まとめ

- AWS AI Factories now bring Anthropic and OpenAI models to customers’ own data centers について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/)

### 関連情報

- [OpenAI on Amazon Bedrock and On-Premises: Security Guide](https://porteden.com/blog/openai-on-amazon-bedrock)
- [Claude On-Premises AWS: AI Factories Explained](https://explainx.ai/blog/aws-claude-on-premises-ai-factories-bedrock-december-2026)
- [AWS and Anthropic bring Claude on-premises via AI Factories](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents)
- [AWS AI Factories product page](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories)