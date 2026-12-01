# Amazon Bedrock AgentCore Policyがサードパーティ製ガードレールに対応

Amazon Bedrock AgentCore now brings third-party guardrails to AgentCore policy

**カテゴリ:** What's New
**公開日:** 2026-12-01T16:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/)

このページでは、AWS What's Newで発表された「Amazon Bedrock AgentCore now brings third-party guardrails to AgentCore policy」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Bedrock AgentCoreポリシーにサードパーティ製ガードレールが一般提供され、既存プロバイダーのセキュリティチェックをエージェントのコード外で適用できるようになりました。本機能は、AIエージェントを構築する組織やセキュリティ・アプリケーションチームに適しております。

## このアップデートで何が変わったか

新機能は、Amazon Bedrock AgentCoreポリシーにおけるサードパーティ製ガードレールの一般提供です。既存プロバイダーのセキュリティチェックを適用し、選択したエージェントアクションの実行前に許可または拒否を決定できます。Check Point Lakera Guard、Netskope AI Guardrails、Rubrik Agent Cloud、SentinelOne Prompt Security、Zscaler AI Guardに対応し、CrowdStrikeはまもなく対応予定です。プロンプト、モデル応答、ツール操作を保護し、強制はエージェントのコード外で行われます。Amazon Bedrock Guardrailsや他のAgentCoreポリシーと組み合わせることができます。結果はAgentCoreオブザーバビリティとAmazon CloudWatchで確認できます。本アップデートは、AIエージェントを構築する組織に適しております。セキュリティチームおよびアプリケーションチームに適しております。お客様は既存のプロバイダーライセンスと認証情報を持ち込み、Age

## 詳細

新機能は、Amazon Bedrock AgentCoreポリシーにおけるサードパーティ製ガードレールの一般提供です。既存プロバイダーのセキュリティチェックを適用し、選択したエージェントアクションの実行前に許可または拒否を決定できます。Check Point Lakera Guard、Netskope AI Guardrails、Rubrik Agent Cloud、SentinelOne Prompt Security、Zscaler AI Guardに対応し、CrowdStrikeはまもなく対応予定です。プロンプト、モデル応答、ツール操作を保護し、強制はエージェントのコード外で行われます。Amazon Bedrock Guardrailsや他のAgentCoreポリシーと組み合わせることができます。結果はAgentCoreオブザーバビリティとAmazon CloudWatchで確認できます。本アップデートは、AIエージェントを構築する組織に適しております。セキュリティチームおよびアプリケーションチームに適しております。お客様は既存のプロバイダーライセンスと認証情報を持ち込み、AgentCoreにプロバイダーを追加し、個別の検出器または既存のプロバイダープロファイルを選択できます。プロバイダーが検出結果を返し、AgentCoreポリシーがお客様のポリシーを適用して最終決定を行います。強制はエージェントのコード外で行われるため、チームはアプリケーションごとにコントロールを再構築する必要がなく、エージェントはそれらをバイパスできません。評価結果、プロバイダーのレイテンシ、エラー、最終決定はAgentCoreオブザーバビリティとAmazon CloudWatchで確認できます。サードパーティ製ガードレールは、AWS GovCloudを除き、AgentCoreポリシーがサポートされているすべてのAWSリージョンで利用可能です。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/)