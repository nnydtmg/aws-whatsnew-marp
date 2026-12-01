---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon CloudWatch Omniがエージェント実験・コスト可視化・SLOに対応

Amazon CloudWatch Omni now includes agent experiments, agent cost, and SLOs

**What's New** | 2026-12-01T08:00:00

---

## 概要

- Amazon CloudWatch Omniにエージェント実験、エージェントコストの可視化、SLOが新たに追加されました。
- これにより、チームはリリース前の品質確認、コスト把握、信頼性目標の測定を行うことができます。

---

## 前提・背景

### 関連する最近の動向

- **CloudWatch Omni: Setup Guide for Apps and AI Agents (2026)**
  [詳細](https://akshayghalme.com/blogs/amazon-cloudwatch-omni-setup-guide)

- **AWS Just Built Observability for AI Agents — CloudWatch Omni Explained**
  [詳細](https://www.youtube.com/watch?v=IvRD51NjoGk)

- **Amazon CloudWatch Omni Explained: Features, Regions, Pricing**
  [詳細](https://upvantix.io/insights/amazon-cloud...

---

## 変更内容・新機能

- Amazon CloudWatch Omniにエージェント実験、エージェントコストの可視化（プレビュー）、サービスレベル目標（SLO）が新たに追加されました。
- エージェント実験では、新しいエージェントバージョンをデータセットに対してテストし、リリース前に合格または不合格を判定できます。
- 前回合格したケースが失敗した場合に実行を失敗させるルールを設定できます。
- CIパイプラインに1つのコマンドを追加してエージェントをゲートできます。
- エージェントコストでは、モデル呼び出しと評価のコストを見積もり、しきい値到達時にアラートできます。
- SLOでは可用性とレイテンシの目標を定義し、達成度、エラーバジェット、バーンレートを追跡できます。
- アラートで調査を自動トリガーできます。
- このアップデートは、エージェントの品質回帰をリリース前に検出したいチームに適しています。
- エージェントコストの把握や信頼性目標の測定をしたいチームにも適しています。

---

## まとめ

- Amazon CloudWatch Omni now includes agent experiments, agent cost, and SLOs について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-omni-agent-observability-v2/)

### 関連情報

- [CloudWatch Omni: Setup Guide for Apps and AI Agents (2026)](https://akshayghalme.com/blogs/amazon-cloudwatch-omni-setup-guide)
- [AWS Just Built Observability for AI Agents — CloudWatch Omni Explained](https://www.youtube.com/watch?v=IvRD51NjoGk)
- [Amazon CloudWatch Omni Explained: Features, Regions, Pricing](https://upvantix.io/insights/amazon-cloudwatch-omni-explained)
- [Understand CloudWatch Omni pricing - Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-understand-pricing.html)