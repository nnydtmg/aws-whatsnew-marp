---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Bedrock AgentCore がエージェント・フリートのコスト可視化と評価値下げを発表

Amazon Bedrock AgentCore adds cost visibility for every agent and fleet, plus lower-cost evaluations

**What's New** | 2026-12-01T16:00:00

---

## 概要

- Amazon Bedrock AgentCoreにコスト可視化機能が追加され、組織はエージェントの支出をほぼリアルタイムで監視・最適化できるようになりました。
- あわせて評価機能の価格も大幅に引き下げられ、すべてのセッションを評価しやすくなりました。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Bedrock AgentCore Pricing Explained for 2026**
  [詳細](https://nerova.ai/costs-roi/amazon-bedrock-agentcore-pricing-explained-2026)

- **AgentCore pricing 2026: Runtime, Code Interpreter, Browser**
  [詳細](https://lizard.build/blog/amazon-bedrock-agentcore-pricing)

- **Amazon Bedrock AgentCore review (2026)**
  [詳細](https://bestsuperintelligent.com/tools/amazon-bedrock-age...

---

## 変更内容・新機能

- Amazon Bedrock AgentCoreに、エージェント、セッション、AWSアカウント全体のほぼリアルタイムのコスト見積もりを提供するコスト可視化機能が追加されました。
- AWS Agent Registryにより、複数のAWSアカウントにわたるエージェントのコストと使用状況を単一のビューで確認できるようになりました。
- AgentCore Observabilityでは、セッション、トレース、スパン単位の推定コストを、モデル推論、コンピューティング、メモリ、ゲートウェイ、ツール別に内訳表示します。
- ビルダーはAmazon CloudWatchアラームを設定し、コストしきい値をプロアクティブに監視できるようになりました。
- AgentCore Evaluationsの組み込み評価ツールの価格は10分の1に、カスタム評価ツールの価格は3分の1に引き下げられました。
- 本アップデートは、AIエージェントの支出を大規模に監視・割り当て・最適化したい組織や、パイロットから本番環境へスケールするチームに適しています。

---

## まとめ

- Amazon Bedrock AgentCore adds cost visibility for every agent and fleet, plus lower-cost evaluations について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)

### 関連情報

- [Amazon Bedrock AgentCore Pricing Explained for 2026](https://nerova.ai/costs-roi/amazon-bedrock-agentcore-pricing-explained-2026)
- [AgentCore pricing 2026: Runtime, Code Interpreter, Browser](https://lizard.build/blog/amazon-bedrock-agentcore-pricing)
- [Amazon Bedrock AgentCore review (2026)](https://bestsuperintelligent.com/tools/amazon-bedrock-agentcore)
- [Amazon Bedrock AgentCore pricing (2026)](https://akalcloud.ai/blog/bedrock-agentcore-pricing)
- [agentlook: Single-pane observability dashboard for Amazon Bedrock AgentCore](https://github.com/govindhi/agentlook)