---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Bedrock AgentCore harness が Amazon Ergo のサポートを開始

Amazon Bedrock AgentCore harness now supports Amazon Ergo

**What's New** | 2026-12-01T17:00:00

---

## 概要

- Amazon Bedrock AgentCoreハーネスがAmazon Ergoに対応し、開発者はコンテキストを維持したまま高速でコスト効率の高い推論モデルを利用できるようになりました。
- 本アップデートは、ソフトウェアエンジニアリングおよびエージェント作業を行う開発者に適しています。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Bedrock AgentCore harness now supports Amazon Ergo**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)

- **Amazon Bedrock AgentCore: 2026 Guide for Production Agents**
  [詳細](https://avahi.ai/blog/amazon-bedrock-agentcore)

- **Amazon Bedrock AgentCore Production Guide (2026)**
  [詳細](https://www.amverio.co/blog/amazon-bedrock-agen...

---

## 変更内容・新機能

- 新機能は、Amazon Bedrock AgentCoreのマネージドエージェントハーネスがAmazon Ergoをサポートしたことです。
- Ergoは、ソフトウェアエンジニアリングとエージェント作業向けに構築された、高速でコスト効率の高いオープンウェイト推論モデルです。
- 開発者はamazon.ergo-1.0をデフォルトに設定するか、単一呼び出しやセッション途中でも切り替えられ、会話のコンテキストは維持されます。エージェントロジックの変更は不要です。
- ハーネスはAmazon Bedrock Converse API経由でクロスリージョン推論プロファイルを使ってErgoを呼び出します。
- モデルIDはプロファイルIDを指定します。US Geoは us.amazon.ergo-1.0、Globalは global.amazon.ergo-1.0です。
- CreateHarness / InvokeHarness API、またはAgentCore CLI / ConsoleでBedrockモデル設定を行います。
- US Geoでは US East (N. Virgini

---

## まとめ

- Amazon Bedrock AgentCore harness now supports Amazon Ergo について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)

### 関連情報

- [Amazon Bedrock AgentCore harness now supports Amazon Ergo](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)
- [Amazon Bedrock AgentCore: 2026 Guide for Production Agents](https://avahi.ai/blog/amazon-bedrock-agentcore)
- [Amazon Bedrock AgentCore Production Guide (2026)](https://www.amverio.co/blog/amazon-bedrock-agentcore-production)
- [Amazon Bedrock AgentCore harness is now generally available](https://aws-news.com/article/2026-06-18-amazon-bedrock-agentcore-harness-is-now-generally-available-go-from-idea-to-production-grade-agent-in-minutes)
- [Release notes for Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)