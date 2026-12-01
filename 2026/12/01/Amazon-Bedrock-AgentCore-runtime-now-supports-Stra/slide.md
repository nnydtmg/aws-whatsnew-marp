---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Bedrock AgentCore runtime が Strands Box のサポートを開始

Amazon Bedrock AgentCore runtime now supports Strands Box

**What's New** | 2026-12-01T16:00:00

---

## 概要

- Amazon Bedrock AgentCore runtimeがStrands Boxに対応し、ポリシーに基づくエージェントの隔離と統制を簡易に導入できるようになりました。
- 手作業での構築を避け、本番と同一ポリシーで検証したい開発者や運用担当者に適した更新です。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Bedrock AgentCore runtime now supports Strands Box - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)

- **Introducing Strands Box: AI agent sandboxes powered by Dogwood | AWS Open Source Blog**
  [詳細](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood)

- **Amazon Bedrock Ag...

---

## 変更内容・新機能

- 新機能は、Amazon Bedrock AgentCore runtimeがStrands Boxのサポートを開始したことです。
- Strands Boxは、Dogwoodで記述したポリシーによりAIエージェントの行動を制限するオープンソースのサンドボックスです。
- AgentCore CLIにより、Box上で動作するプロジェクトの作成、本番と同一ポリシーでのローカル検証、数コマンドでのデプロイが可能です。
- 各セッションは専用のmicroVMで隔離され、ファイルパス、コマンド、HTTPリクエスト、MCPツール呼び出しがポリシーに照らして検査されます。
- 許可された要求はAgentCore gatewayを経由し、認証情報はAgentCore identityから付与されるため、エージェントは認証情報を保持しません。
- 本番向けにはインターネット経路のないVPCへruntimeを配置でき、許可および拒否の判定はAmazon CloudWatch Logsに記録されます。
- 本更新は、手作業でのパッケージ化とAWSリソース設定を避けてStrands Boxをクラウド運用し

---

## まとめ

- Amazon Bedrock AgentCore runtime now supports Strands Box について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)

### 関連情報

- [Amazon Bedrock AgentCore runtime now supports Strands Box - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)
- [Introducing Strands Box: AI agent sandboxes powered by Dogwood | AWS Open Source Blog](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood)
- [Amazon Bedrock Agents vs AgentCore + Strands (2026)](https://www.cipherprojects.com/blog/posts/bedrock-agents-vs-agentcore-strands)
- [Strands Agents and Strands Box: Dogwood is a policy language, not a microVM](https://ai.satyajit.si/articles/strands-agents-and-box)