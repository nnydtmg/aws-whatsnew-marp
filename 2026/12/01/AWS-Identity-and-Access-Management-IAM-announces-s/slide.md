---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS IAMがエージェントおよびワークロードアイデンティティをサポート（プレビュー）

AWS Identity and Access Management (IAM) announces support for agent and workload identity (preview)

**What's New** | 2026-12-01T08:00:00

---

## 概要

- AWS IAMは、検証可能なAIエージェントおよびワークロードアイデンティティのサポートをプレビューとして発表しました。
- 本機能は、エージェントごとの正確な識別・認証・認可・監査を必要とするお客様に適しています。

---

## 前提・背景

### 関連する最近の動向

- **Agent identity IAM 2026: NHI, Okta, Entra ID, SPIFFE**
  [詳細](https://agentmodeai.com/agent-identity-iam-architecture-nhi)

- **AWS IAM Explained (2026): Users vs Roles, 9 Policy Types, SCPs and RCPs**
  [詳細](https://www.ajayk.sh/blog/aws-iam-explained-roles-policies-2026)

- **AI Agent IAM for AWS Payment Systems**
  [詳細](https://www.syncyourcloud.io/insights/ai-agent-identity-...

---

## 変更内容・新機能

AWS Identity and Access Management (IAM) announces support for verifiable AI agent and workload identities, now in preview. Each agent or workload (a non-human caller, such as an application, service, or automated workflow) gets its own identity that builds on existing IAM roles. The role defines what it can do. The identity shows exactly which agent made each request. You can reference the identity in IAM policies and audit it in AWS CloudTrail. Identities can be defined in the context of your 

---

## ユースケース

AWS Identity and Access Management (IAM) announces support for verifiable AI agent and workload identities, now in preview. Each agent or workload (a non-human caller, such as an application, service, or automated workflow) gets its own identity that builds on existing IAM roles. The role defines wh

---

## まとめ

- AWS Identity and Access Management (IAM) announces support for agent and workload identity (preview) について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)

### 関連情報

- [Agent identity IAM 2026: NHI, Okta, Entra ID, SPIFFE](https://agentmodeai.com/agent-identity-iam-architecture-nhi)
- [AWS IAM Explained (2026): Users vs Roles, 9 Policy Types, SCPs and RCPs](https://www.ajayk.sh/blog/aws-iam-explained-roles-policies-2026)
- [AI Agent IAM for AWS Payment Systems](https://www.syncyourcloud.io/insights/ai-agent-identity-access-management-aws-payment-systems)
- [AWS Expands Trusted Identity Propagation to Federation and Workloads](https://codiatech.com/en/blog/aws-iam-trusted-identity-propagation)
- [OpenA2A AIM (Agent Identity Management) and AWS IAM](https://opena2a.org/vs/aws-iam)