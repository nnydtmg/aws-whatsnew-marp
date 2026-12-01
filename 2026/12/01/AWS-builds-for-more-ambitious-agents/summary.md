# AWSがAmazon ErgoとAWS Greenlightを発表、野心的なエージェント構築を支援

AWS builds for more ambitious agents

**カテゴリ:** AWS Blog
**公開日:** 2026-12-01T17:52:24
**元記事:** [元記事](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)

このページでは、AWS What's Newで発表された「AWS builds for more ambitious agents」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWSは、エージェントを大規模に活用するための新モデルAmazon Ergoと制御サービスAWS Greenlightなどを発表しました。本更新は、コストと権限を適切に管理しながらエージェントに高度な業務を任せたい企業のお客様に適しております。re:Invent 2026で、トークンからタスクへ、承認から権限へ、チップからシステムへという三つの観点から、エージェントを大規模に業務適用するためのモデル・ガバナンス・インフラを一括して発表しました。

## このアップデートで何が変わったか

新機能は、Amazon Bedrockで一般提供されたフロンティアオープンウェイトモデルのAmazon Ergoです。Amazon Ergoはソフトウェアエンジニアリングとエージェントワークフロー向けに高速かつ低コストで動作します。出力400トークン/秒以上、入力$1/100万トークン、出力$3/100万トークン。Turboモードは2,200トークン/秒（リミテッドプレビュー）。Kimi K3.1 Pro比で50%高速・10%低コスト、Opus 5.5比で3.5倍高速・1/10のコスト。ウェイトはオープンでSageMaker AIでのカスタマイズも可能。AWS Greenlightはプレビューの自動推論サービスで、ポリシーを決定的な規則に変換しエージェントの行動を外部で強制します。Amazon Bedrock Gateway（リミテッドプレビュー）、スマートルーティング、エージェント向けIAM、CloudWatch Omniのエージェント実験、AWS Assuranceも追加。インフラ面ではGraviton5、Trn3SR、Trainium4、P7-VeraRubin UltraSer

## 対象ユーザー

新機能は、Amazon Bedrockで一般提供されたフロンティアオープンウェイトモデルのAmazon Ergoです。Amazon Ergoはソフトウェアエンジニアリングとエージェントワークフロー向けに高速かつ低コストで動作します。出力400トークン/秒以上、入力$1/100万トークン、出力$3/100万トークン。Turboモードは2,200トークン/秒（リミテッドプレビュー）。Kimi K3.1 Pro比で50%高速・10%低コスト、Opus 5.5比で3.5倍高速・1/10のコスト。ウェイトはオープンでSageMaker AIでのカスタマイズも可能。AWS Greenlightはプレビュー

## 詳細

新機能は、Amazon Bedrockで一般提供されたフロンティアオープンウェイトモデルのAmazon Ergoです。Amazon Ergoはソフトウェアエンジニアリングとエージェントワークフロー向けに高速かつ低コストで動作します。出力400トークン/秒以上、入力$1/100万トークン、出力$3/100万トークン。Turboモードは2,200トークン/秒（リミテッドプレビュー）。Kimi K3.1 Pro比で50%高速・10%低コスト、Opus 5.5比で3.5倍高速・1/10のコスト。ウェイトはオープンでSageMaker AIでのカスタマイズも可能。AWS Greenlightはプレビューの自動推論サービスで、ポリシーを決定的な規則に変換しエージェントの行動を外部で強制します。Amazon Bedrock Gateway（リミテッドプレビュー）、スマートルーティング、エージェント向けIAM、CloudWatch Omniのエージェント実験、AWS Assuranceも追加。インフラ面ではGraviton5、Trn3SR、Trainium4、P7-VeraRubin UltraServers、Nitro v7を発表。Cox AutomotiveはAgentCoreで1年未満で生産環17解決策を運用。品質・コスト・権限を管理しながら複雑なタスクをエージェントに任せたいチームに有用です。

## 参考リンク

- [元記事](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)