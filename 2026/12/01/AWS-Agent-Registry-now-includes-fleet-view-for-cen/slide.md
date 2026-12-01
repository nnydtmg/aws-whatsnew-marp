---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Agent Registryにフリートビューが追加、一元的なエージェント統治が可能に

AWS Agent Registry now includes fleet view for centralized agent governance

**What's New** | 2026-12-01T16:00:00

---

## 概要

- AWS Agent Registryに、組織全体のエージェントを一元的に把握し統治できるフリートビューが追加されました。
- 本機能は、集中的なエージェントガバナンスを必要とするプラットフォーム管理者に適しています。

---

## 前提・背景

### これまでの課題

AWS Agent Registryにフリートビューが追加されました。プラットフォーム管理者はAWS組織全体で稼働するすべてのエージェントを一画面で確認できます。リスクシグナルの表示、ワンクリック隔離、検出ポリシーの設定が可能です。Registryは既にAgentCore RuntimeおよびAgentCore Gateway上のエージェントを自動検出しており、フリートビューによりAmazon Quick、Amazon EKS、AWS DevOps Agent上のエージェントも対象となります。E

---

### 関連する最近の動向

- **AWS Just Launched an Agent Registry: What Engineers Need to Know About Governing AI Agents at Scale**
  [詳細](ht...

---

## 変更内容・新機能

AWS Agent Registryにフリートビューが追加されました。プラットフォーム管理者はAWS組織全体で稼働するすべてのエージェントを一画面で確認できます。リスクシグナルの表示、ワンクリック隔離、検出ポリシーの設定が可能です。Registryは既にAgentCore RuntimeおよびAgentCore Gateway上のエージェントを自動検出しており、フリートビューによりAmazon Quick、Amazon EKS、AWS DevOps Agent上のエージェントも対象となります。EKSエージェントはデプロイに予約ラベルを追加して宣言します。AWS Continuumとの統合により、登録されていないシャドウエージェントも表示できます（プレビュー）。各エージェントのレコードにはAWS IAM Workload Identity（プレビュー）のワークロードID、コストと使用量（プレビュー）も表示されます。管理者は組織独自のリスクデータを各エージェントのレコードに追加し、承認ワークフローで本番移行を判断できます。問題のあるAgentCore Runtimeエージェントはワンクリッ

---

## まとめ

- AWS Agent Registry now includes fleet view for centralized agent governance について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/)

### 関連情報

- [AWS Just Launched an Agent Registry: What Engineers Need to Know About Governing AI Agents at Scale](https://interviewkickstart.com/blogs/articles/aws-just-launched-an-agent-registry-what-engineers-need-to-know-about-governing-ai-agents-at-scale)
- [AWS Agent Registry: What It Governs, What It Doesn't [2026]](https://atlan.com/know/ai-agent/aws/what-is-aws-agent-registry)
- [AWS Launches Agent Registry in Bedrock AgentCore, Giving Enterprises a Centralized Catalog for Agent Sprawl](https://newclawtimes.com/articles/aws-agent-registry-bedrock-agentcore-enterprise-agent-governance-preview)
- [AI Agent Registry: Your System of Record [2026]](https://www.waxell.ai/blog/ai-agent-registry-system-of-record)
- [The future of managing agents at scale: AWS Agent Registry now in preview](https://aws-news.com/article/2026-04-09-the-future-of-managing-agents-at-scale-aws-agent-registry-now-in-preview)