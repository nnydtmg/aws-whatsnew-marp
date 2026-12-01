---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon BedrockでClaude Managed Agentsがプレビュー提供開始

Claude Managed Agents for Amazon Bedrock is now available in preview

**What's New** | 2026-12-01T16:00:00

---

## 概要

- Claude Managed Agents for Amazon Bedrockがプレビューで提供開始され、AWS環境内で長時間稼働する自律型エージェントをフルマネージドでご利用いただけます。
- 既存のIAMや暗号化、監査統制を維持したまま、近代化やセキュリティ、研究、監査などの作業を自動化したいお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **Claude Managed Agents for Amazon Bedrock is now available in preview**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)

- **Claude Managed Agents vs AWS Bedrock AgentCore (2026)**
  [詳細](https://www.runtm.com/compare/claude-managed-agents-vs-bedrock-agentcore)

- **Managed Agents Compared: Claude, Google, AWS, Multi-Harnes...

---

## 変更内容・新機能

Claude Managed Agents for Amazon Bedrockは、AWSが運用するフルマネージドサービスです。既存のAWS環境内でClaudeエージェントを実行できます。AnthropicがClaude向けに調整しており、ツール呼び出し、コンテキスト処理、リトライがモデルの挙動に合わせています。計画、コードの作成・実行、ツール呼び出し、長時間の複数ステップ作業が可能です。入出力データはAWS内に保持され、アクセスは既存のAWS身元・権限で統制できます。データは保存時暗号化され、エージェントのツールとコードは自社のAWSアカウント内で実行されます。IAMでエージェントとセッションへのアクセスを制御し、CloudTrailとCloudWatchで活動を監査・追跡できます。北米、南米、ヨーロッパ、アジアパシフィックの14リージョンで利用可能です。追加料金はなく、ClaudeモデルとAWSリソースの料金のみです。レガシーシステムの近代化、セキュリティインシデント管理、研究実験の実行、監査証拠の収集などの自動化に適しています。Amazon BedrockコンソールまたはAnth

---

## まとめ

- Claude Managed Agents for Amazon Bedrock is now available in preview について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)

### 関連情報

- [Claude Managed Agents for Amazon Bedrock is now available in preview](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)
- [Claude Managed Agents vs AWS Bedrock AgentCore (2026)](https://www.runtm.com/compare/claude-managed-agents-vs-bedrock-agentcore)
- [Managed Agents Compared: Claude, Google, AWS, Multi-Harness](https://harnessrouter.ai/blog/managed-agents)