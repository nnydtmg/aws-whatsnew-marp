---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS ContinuumがOpenAI Daybreakと統合、Codex内で脆弱性を優先修正

AWS Continuum for code vulnerabilities now integrates with OpenAI Daybreak

**What's New** | 2026-12-01T08:00:00

---

## 概要

- AWS Continuum for code vulnerabilitiesがOpenAI Daybreakと統合され、開発者はCodex内で重要な脆弱性を優先的に修正できるようになりました。
- ContinuumはAWS環境の証拠（ネットワークパスやアクセスポリシー）で実際の露出を確認し、ビジネス影響に基づいて脆弱性を優先度付けます。
- 提案されたパッチをCodexがコードへ適応し、ビルドとテストで確認します。

---

## 前提・背景

### これまでの課題

Continuumはコードが書かれる場所であるCodex内にセキュリティを提供します。AWS Continuumへのアクセス権限を持つ開発者は、Daybreak経由で検知結果と証拠をCodexに取り込めます。ContinuumはネットワークパスやアクセスポリシーなどAWS環境の証拠を用いて実際の露出を確認し、ビジネス影響に基づいて脆弱性を優先度付けます。チームはノイズを追いかけず、本当に重要な問題に集中できます。Continuumがパッチを提案すると、Codexが対象コードへ適応し、ビルドと既存

---

### 関連する最近の動向

- **AWS and OpenAI partner to help enterprises scale AI securely**
  [詳細](https://www.aboutamazon.com/news/aws/aws-...

---

## 変更内容・新機能

AWSは、AWS Continuum for code vulnerabilitiesがOpenAI Daybreakと統合されたことを発表しました。ContinuumはDaybreakの検知結果をAWS環境に照らして検証・優先度付けし、開発者はCodexから離れずに本当に重要な脆弱性を修正できます。同じ脆弱性でも、ネットワーク露出やアクセス権限によって某配備では到達不能で、別の配備では顧客データを露出することがあります。環境コンテキストがないと、今すぐ修正すべきか判断できません。

利用可能リージョンはAWS Regionテーブルを参照してください。詳細はAWS Continuum製品ページをご覧ください。

---

## まとめ

- AWS Continuum for code vulnerabilities now integrates with OpenAI Daybreak について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-integrates-openai-daybreak/)

### 関連情報

- [AWS and OpenAI partner to help enterprises scale AI securely](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)
- [AWS Continuum AI coding agents security](https://awsarch.io/devops/cloud/architecture/security/2026/09/02/aws-continuum-ai-coding-agents-security.html)
- [AWS Plans Continuum Integrations for Claude Code, Codex and Kiro](https://letsdatascience.com/news/aws-plans-continuum-integrations-for-claude-code-codex-and-k-21e48a9e)
- [Amazon Anthropic Ties Face an OpenAI Test as AWS Continuum Expands](https://www.remio.ai/post/amazon-anthropic-ties-face-an-openai-test-as-aws-continuum-expands)
- [AWS Continuum Integrates OpenAI and Anthropic for Enhanced AI Security](https://www.welcome.ai/content/aws-continuum-integrates-openai-and-anthropic-for-enhanced-ai-security)