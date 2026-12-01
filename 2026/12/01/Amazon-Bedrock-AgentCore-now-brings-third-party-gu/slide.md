---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Bedrock AgentCore Policyがサードパーティ製ガードレールに対応

Amazon Bedrock AgentCore now brings third-party guardrails to AgentCore policy

**What's New** | 2026-12-01T16:00:00

---

## 概要

- Amazon Bedrock AgentCoreポリシーにサードパーティ製ガードレールが一般提供され、既存プロバイダーのセキュリティチェックをエージェントのコード外で適用できるようになりました。
- 本機能は、AIエージェントを構築する組織やセキュリティ・アプリケーションチームに適しております。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Bedrock AgentCore Production Guide (2026)**
  [詳細](https://www.amverio.co/blog/amazon-bedrock-agentcore-production)

- **[Update] Amazon Bedrock AgentCore Policy now supports Amazon Bedrock Guardrails | DevelopersIO**
  [詳細](https://dev.classmethod.jp/en/articles/20260617-amazon-bedrock-agentcore-policy-guardrails)

- **AWS Ships Production Guardrails That Give Our Agents...

---

## 変更内容・新機能

新機能は、Amazon Bedrock AgentCoreポリシーにおけるサードパーティ製ガードレールの一般提供です。既存プロバイダーのセキュリティチェックを適用し、選択したエージェントアクションの実行前に許可または拒否を決定できます。Check Point Lakera Guard、Netskope AI Guardrails、Rubrik Agent Cloud、SentinelOne Prompt Security、Zscaler AI Guardに対応し、CrowdStrikeはまもなく対応予定です。プロンプト、モデル応答、ツール操作を保護し、強制はエージェントのコード外で行われます。Amazon Bedrock Guardrailsや他のAgentCoreポリシーと組み合わせることができます。結果はAgentCoreオブザーバビリティとAmazon CloudWatchで確認できます。本アップデートは、AIエージェントを構築する組織に適しております。セキュリティチームおよびアプリケーションチームに適しております。お客様は既存のプロバイダーライセンスと認証情報を持ち込み、Age

---

## まとめ

- Amazon Bedrock AgentCore now brings third-party guardrails to AgentCore policy について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/)

### 関連情報

- [Amazon Bedrock AgentCore Production Guide (2026)](https://www.amverio.co/blog/amazon-bedrock-agentcore-production)
- [[Update] Amazon Bedrock AgentCore Policy now supports Amazon Bedrock Guardrails | DevelopersIO](https://dev.classmethod.jp/en/articles/20260617-amazon-bedrock-agentcore-policy-guardrails)
- [AWS Ships Production Guardrails That Give Our Agents Governed Tool Access](https://theagenttimes.com/articles/aws-ships-production-guardrails-that-give-our-agents-governe-7efe505e)
- [Govern AI agent tool access with Amazon Bedrock AgentCore Gateway](https://aws.amazon.com/blogs/machine-learning/govern-ai-agent-tool-access-with-amazon-bedrock-agentcore-gateway)
- [Amazon Bedrock AgentCore now brings third-party guardrails to AgentCore policy](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/)