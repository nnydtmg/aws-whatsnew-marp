---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWSがAmazon ErgoとAWS Greenlightを発表、野心的なエージェント構築を支援

AWS builds for more ambitious agents

**AWS Blog** | 2026-12-01T17:52:24

---

## 概要

- AWSは、エージェントを大規模に活用するための新モデルAmazon Ergoと制御サービスAWS Greenlightなどを発表しました。
- 本更新は、コストと権限を適切に管理しながらエージェントに高度な業務を任せたい企業のお客様に適しております。
- re:Invent 2026で、トークンからタスクへ、承認から権限へ、チップからシステムへという三つの観点から、エージェントを大規模に業務適用するためのモデル・ガバナンス・インフラを一括して発表しました。

---

## 前提・背景

### 関連する最近の動向

- **AWS builds for more ambitious agents | Amazon Web Services**
  [詳細](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)

- **Amazon Bedrock AgentCore: The Infrastructure Layer Powering AWS's Agentic AI Push in 2026**
  [詳細](https://builder.aws.com/content/3J0oyp4Y3Z0LW307uCc3a2cYIHV/amazon-bedrock-agent-core-the-infrastructure-layer-powering-awss-agentic-ai-p...

---

## 変更内容・新機能

新機能は、Amazon Bedrockで一般提供されたフロンティアオープンウェイトモデルのAmazon Ergoです。Amazon Ergoはソフトウェアエンジニアリングとエージェントワークフロー向けに高速かつ低コストで動作します。出力400トークン/秒以上、入力$1/100万トークン、出力$3/100万トークン。Turboモードは2,200トークン/秒（リミテッドプレビュー）。Kimi K3.1 Pro比で50%高速・10%低コスト、Opus 5.5比で3.5倍高速・1/10のコスト。ウェイトはオープンでSageMaker AIでのカスタマイズも可能。AWS Greenlightはプレビューの自動推論サービスで、ポリシーを決定的な規則に変換しエージェントの行動を外部で強制します。Amazon Bedrock Gateway（リミテッドプレビュー）、スマートルーティング、エージェント向けIAM、CloudWatch Omniのエージェント実験、AWS Assuranceも追加。インフラ面ではGraviton5、Trn3SR、Trainium4、P7-VeraRubin UltraSer

---

## まとめ

- AWS builds for more ambitious agents について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)

### 関連情報

- [AWS builds for more ambitious agents | Amazon Web Services](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)
- [Amazon Bedrock AgentCore: The Infrastructure Layer Powering AWS's Agentic AI Push in 2026](https://builder.aws.com/content/3J0oyp4Y3Z0LW307uCc3a2cYIHV/amazon-bedrock-agent-core-the-infrastructure-layer-powering-awss-agentic-ai-push-in)