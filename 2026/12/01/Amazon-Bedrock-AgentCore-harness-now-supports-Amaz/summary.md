# Amazon Bedrock AgentCore harness が Amazon Ergo のサポートを開始

Amazon Bedrock AgentCore harness now supports Amazon Ergo

**カテゴリ:** What's New
**公開日:** 2026-12-01T17:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)

このページでは、AWS What's Newで発表された「Amazon Bedrock AgentCore harness now supports Amazon Ergo」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Bedrock AgentCoreハーネスがAmazon Ergoに対応し、開発者はコンテキストを維持したまま高速でコスト効率の高い推論モデルを利用できるようになりました。本アップデートは、ソフトウェアエンジニアリングおよびエージェント作業を行う開発者に適しています。

## このアップデートで何が変わったか

- 新機能は、Amazon Bedrock AgentCoreのマネージドエージェントハーネスがAmazon Ergoをサポートしたことです。
- Ergoは、ソフトウェアエンジニアリングとエージェント作業向けに構築された、高速でコスト効率の高いオープンウェイト推論モデルです。
- 開発者はamazon.ergo-1.0をデフォルトに設定するか、単一呼び出しやセッション途中でも切り替えられ、会話のコンテキストは維持されます。エージェントロジックの変更は不要です。
- ハーネスはAmazon Bedrock Converse API経由でクロスリージョン推論プロファイルを使ってErgoを呼び出します。
- モデルIDはプロファイルIDを指定します。US Geoは us.amazon.ergo-1.0、Globalは global.amazon.ergo-1.0です。
- CreateHarness / InvokeHarness API、またはAgentCore CLI / ConsoleでBedrockモデル設定を行います。
- US Geoでは US East (N. Virgini

## 対象ユーザー

- 新機能は、Amazon Bedrock AgentCoreのマネージドエージェントハーネスがAmazon Ergoをサポートしたことです。
- Ergoは、ソフトウェアエンジニアリングとエージェント作業向けに構築された、高速でコスト効率の高いオープンウェイト推論モデルです。
- 開発者はamazon.ergo-1.0をデフォルトに設定するか、単一呼び出しやセッション途中でも切り替えられ、会話のコンテキストは維持されます。エージェントロジックの変更は不要です。
- ハーネスはAmazon Bedrock Converse API経由でクロスリージョン推論プロファイルを使ってErgoを呼び出し

## 詳細

- 新機能は、Amazon Bedrock AgentCoreのマネージドエージェントハーネスがAmazon Ergoをサポートしたことです。
- Ergoは、ソフトウェアエンジニアリングとエージェント作業向けに構築された、高速でコスト効率の高いオープンウェイト推論モデルです。
- 開発者はamazon.ergo-1.0をデフォルトに設定するか、単一呼び出しやセッション途中でも切り替えられ、会話のコンテキストは維持されます。エージェントロジックの変更は不要です。
- ハーネスはAmazon Bedrock Converse API経由でクロスリージョン推論プロファイルを使ってErgoを呼び出します。
- モデルIDはプロファイルIDを指定します。US Geoは us.amazon.ergo-1.0、Globalは global.amazon.ergo-1.0です。
- CreateHarness / InvokeHarness API、またはAgentCore CLI / ConsoleでBedrockモデル設定を行います。
- US Geoでは US East (N. Virginia / us-east-1)、US East (Ohio / us-east-2)、US West (Oregon / us-west-2) でハーネスを実行できます。
- Globalプロファイル対応リージョンでは、任意の対応AWSリージョンでハーネスを実行できます。
- 本アップデートは、ソフトウェアエンジニアリングおよびエージェント作業向けに高速でコスト効率の高い推論モデルを利用したい開発者に適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)