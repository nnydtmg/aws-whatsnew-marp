# Amazon Ergo オープンウェイト基盤モデルが Amazon Bedrock で利用可能に

Amazon Ergo open weight foundation model is now available on Amazon Bedrock

**カテゴリ:** What's New
**公開日:** 2026-12-01T16:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)

このページでは、AWS What's Newで発表された「Amazon Ergo open weight foundation model is now available on Amazon Bedrock」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon ErgoがAmazon Bedrockでご利用いただけるようになり、開発者の皆様は高速かつ低コストでセキュアにソフトウェアエンジニアリングとエージェント型ワークフローを構築できます。

## このアップデートで何が変わったか

ソフトウェアエンジニアリングおよびエージェント型AIワークフロー向けのオープンウェイト基盤モデルAmazon ErgoがAmazon Bedrockで利用可能になった。新機能の構築、コードのデバッグや近代化、複数ステップのワークフロー自動化が可能。ウェイトのカスタマイズ、SageMaker AIでのファインチューニング、高速かつ低コストな推論、エンタープライズグレードのセキュリティが利用できる。

利用可能リージョン: US cross-Region inference（us-east-1, us-west-2, us-west-1, us-east-2）とGlobal cross-Region inference。中国では利用不可。モデルID: amazon.ergo-1.0 / us.amazon.ergo-1.0 / global.amazon.ergo-1.0。

## 対象ユーザー

ソフトウェアエンジニアリングおよびエージェント型AIワークフロー向けのオープンウェイト基盤モデルAmazon ErgoがAmazon Bedrockで利用可能になった。新機能の構築、コードのデバッグや近代化、複数ステップのワークフロー自動化が可能。ウェイトのカスタマイズ、SageMaker AIでのファインチューニング、高速かつ低コストな推論、エンタープライズグレードのセキュリティが利用できる。

## 詳細

ソフトウェアエンジニアリングおよびエージェント型AIワークフロー向けのオープンウェイト基盤モデルAmazon ErgoがAmazon Bedrockで利用可能になった。新機能の構築、コードのデバッグや近代化、複数ステップのワークフロー自動化が可能。ウェイトのカスタマイズ、SageMaker AIでのファインチューニング、高速かつ低コストな推論、エンタープライズグレードのセキュリティが利用できる。

モデル仕様: Mixture-of-Experts transformer、総パラメータ1.1T、トークンあたりアクティブパラメータ55B、コンテキストウィンドウ1Mトークン、最大出力128Kトークン。推論速度は400 output tokens/sec、Turboモード（限定プレビュー）で2200 tokens/sec。価格は入力$1/1M tokens、出力$3/1M tokens、キャッシュ読み込み$0.03/1M tokens。

セキュリティ: Zero Data Retention、Zero Operator Access、プロンプト・出力はモデル訓練に未使用、IP照償保険あり。ウェイトはHugging Faceからダウンロード可能。Claude Code、Codex、Kiro、OpenCodeと互換。

利用可能リージョン: US cross-Region inference（us-east-1, us-west-2, us-west-1, us-east-2）とGlobal cross-Region inference。中国では利用不可。モデルID: amazon.ergo-1.0 / us.amazon.ergo-1.0 / global.amazon.ergo-1.0。

ベンチマーク: DeepSWE, FrontierSWE v2, Terminal-Bench 4.0, ProgramBench, FMR-Bench（AI SWE, Ultra Long Horizon, Code Quality）で米国オープンウェイトモデル中1位。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)