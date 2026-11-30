---
marp: true
theme: aws-whatsnew
paginate: true
---

# AgentCore harnessの外部ツール統合がプレビューで利用可能に

Simplified external tool integration for AgentCore harness is now available in preview

**What's New** | 2026-11-29T17:00:00

---

## 概要

- Amazon Bedrock AgentCoreは、外部ツール接続を簡素化する新しいコンソール体験をプレビューで提供しています。
- 本機能は、管理者と開発者の双方の作業を効率化します。

---

## 前提・背景

### これまでの課題

- 新しい機能は、Amazon Bedrock AgentCoreのハーネスエージェントを外部ツールへ接続する簡素化されたコンソール体験です。
- 管理者はツールを一度設定し、エージェントが実行できるアクションを承認できます。
- 開発者は認証情報やGatewayリソースを扱わずに、ツールをAgentCoreハーネスへ接続できます。
- 管理者はAWSが維持するカタログからコネクタを選択できます（GitHub、Atlassian、Stripe、PagerDuty、Linear、Zapier）。互

---

### 関連する最近の動向

- **Amazon Bedrock AgentCore Architecture Diagram: The Complete Guide (2026)**
  [詳細](https://architecturediagram.a...

---

## 変更内容・新機能

- 新しい機能は、Amazon Bedrock AgentCoreのハーネスエージェントを外部ツールへ接続する簡素化されたコンソール体験です。
- 管理者はツールを一度設定し、エージェントが実行できるアクションを承認できます。
- 開発者は認証情報やGatewayリソースを扱わずに、ツールをAgentCoreハーネスへ接続できます。
- 管理者はAWSが維持するカタログからコネクタを選択できます（GitHub、Atlassian、Stripe、PagerDuty、Linear、Zapier）。互換性のある公開MCPエンドポイントも追加可能です。
- AgentCoreがルーティング、認証、ツール実行を処理し、承認済みツールセットをすべての呼び出しで強制します。
- プライベートVPCターゲットや直接的なゲートウェイ制御が必要な場合は、従来のAgentCore Gatewayを引き続き使用できます。
- 本アップデートは、複雑なゲートウェイ構築を管理していた開発者に適しています。
- 本アップデートは、ツールの設定と承認を担当する管理者に適しています。

---

## まとめ

- Simplified external tool integration for AgentCore harness is now available in preview について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-connections-preview/)

### 関連情報

- [Amazon Bedrock AgentCore Architecture Diagram: The Complete Guide (2026)](https://architecturediagram.ai/blog/aws-bedrock-agentcore-architecture)
- [AWS Bedrock AgentCore: The Complete 2026 Guide](https://pingax.com/aws-bedrock-agentcore-the-complete-2025-guide)
- [Amazon Bedrock AgentCore now available in preview - AWS](https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-bedrock-agentcore-preview)
- [Introducing Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/aws/introducing-amazon-bedrock-agentcore-securely-deploy-and-operate-ai-agents-at-any-scale?nc2=h_dsc_ex)
- [Amazon Bedrock AgentCore: 2026 Guide for Production Agents](https://avahi.ai/blog/amazon-bedrock-agentcore)