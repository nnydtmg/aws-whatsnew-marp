# AWS IAMがエージェントおよびワークロードアイデンティティをサポート（プレビュー）

AWS Identity and Access Management (IAM) announces support for agent and workload identity (preview)

**カテゴリ:** What's New
**公開日:** 2026-12-01T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)

このページでは、AWS What's Newで発表された「AWS Identity and Access Management (IAM) announces support for agent and workload identity (preview)」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS IAMは、検証可能なAIエージェントおよびワークロードアイデンティティのサポートをプレビューとして発表しました。本機能は、エージェントごとの正確な識別・認証・認可・監査を必要とするお客様に適しています。

## このアップデートで何が変わったか

AWS Identity and Access Management (IAM) announces support for verifiable AI agent and workload identities, now in preview. Each agent or workload (a non-human caller, such as an application, service, or automated workflow) gets its own identity that builds on existing IAM roles. The role defines what it can do. The identity shows exactly which agent made each request. You can reference the identity in IAM policies and audit it in AWS CloudTrail. Identities can be defined in the context of your 

## 対象ユーザー

AWS Identity and Access Management (IAM) announces support for verifiable AI agent and workload identities, now in preview. Each agent or workload (a non-human caller, such as an application, service, or automated workflow) gets its own identity that builds on existing IAM roles. The role defines wh

## 活用シーン

AWS Identity and Access Management (IAM) announces support for verifiable AI agent and workload identities, now in preview. Each agent or workload (a non-human caller, such as an application, service, or automated workflow) gets its own identity that builds on existing IAM roles. The role defines wh

## 詳細

AWS Identity and Access Management (IAM) announces support for verifiable AI agent and workload identities, now in preview. Each agent or workload (a non-human caller, such as an application, service, or automated workflow) gets its own identity that builds on existing IAM roles. The role defines what it can do. The identity shows exactly which agent made each request. You can reference the identity in IAM policies and audit it in AWS CloudTrail. Identities can be defined in the context of your own business, using names you choose. Identities are SPIFFE (Secure Production Identity Framework for Everyone) compliant. AWS issues each identity only after the service running the workload proves what it is. Short-lived credentials, including JSON Web Tokens and X.509 certificates, renew automatically and work with AWS, your APIs, and third-party services. Set up once per account or organization and scale to millions of agents and workloads. IAM for agents is a set of capabilities that help you identify, authenticate, and authorize AI agents. Alongside agent and workload identity, it includes AWS IAM Credential Broker (preview), which gets agents credentials for external services, and Enterprise-Managed Authorization for AWS Sign-In, which simplifies agent access to the AWS MCP Server. Agent and workload identities work with Amazon Elastic Kubernetes Service (Amazon EKS), Amazon Bedrock AgentCore Runtime, and Amazon Bedrock AgentCore Gateway in all commercial AWS Regions. Visit the IAM for agents page and the IAM User Guide to learn more. 新機能は、AWS IAMにおける検証可能なAIエージェントおよびワークロードアイデンティティのサポート（プレビュー）です。各エージェントやワークロードは既存のIAMロールに基づく独自のアイデンティティを持ち、リクエスト元を正確に特定できます。アイデンティティはSPIFFE準拠であり、短期間のJWTおよびX.509証明書が自動更新されます。IAMポリシーでの参照とAWS CloudTrailでの監査が可能です。本アップデートは、AIエージェントや非ヒューマンワークロードの識別・認証・認可を必要とするお客様に適しています。Amazon EKS、Amazon Bedrock AgentCore Runtime、Amazon Bedrock AgentCore Gatewayをご利用のお客様に有用です。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)