# Amazon Bedrock AgentCore runtime が Strands Box のサポートを開始

Amazon Bedrock AgentCore runtime now supports Strands Box

**カテゴリ:** What's New
**公開日:** 2026-12-01T16:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)

このページでは、AWS What's Newで発表された「Amazon Bedrock AgentCore runtime now supports Strands Box」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Bedrock AgentCore runtimeがStrands Boxに対応し、ポリシーに基づくエージェントの隔離と統制を簡易に導入できるようになりました。手作業での構築を避け、本番と同一ポリシーで検証したい開発者や運用担当者に適した更新です。

## このアップデートで何が変わったか

- 新機能は、Amazon Bedrock AgentCore runtimeがStrands Boxのサポートを開始したことです。
- Strands Boxは、Dogwoodで記述したポリシーによりAIエージェントの行動を制限するオープンソースのサンドボックスです。
- AgentCore CLIにより、Box上で動作するプロジェクトの作成、本番と同一ポリシーでのローカル検証、数コマンドでのデプロイが可能です。
- 各セッションは専用のmicroVMで隔離され、ファイルパス、コマンド、HTTPリクエスト、MCPツール呼び出しがポリシーに照らして検査されます。
- 許可された要求はAgentCore gatewayを経由し、認証情報はAgentCore identityから付与されるため、エージェントは認証情報を保持しません。
- 本番向けにはインターネット経路のないVPCへruntimeを配置でき、許可および拒否の判定はAmazon CloudWatch Logsに記録されます。
- 本更新は、手作業でのパッケージ化とAWSリソース設定を避けてStrands Boxをクラウド運用し

## 対象ユーザー

- 新機能は、Amazon Bedrock AgentCore runtimeがStrands Boxのサポートを開始したことです。
- Strands Boxは、Dogwoodで記述したポリシーによりAIエージェントの行動を制限するオープンソースのサンドボックスです。
- AgentCore CLIにより、Box上で動作するプロジェクトの作成、本番と同一ポリシーでのローカル検証、数コマンドでのデプロイが可能です。
- 各セッションは専用のmicroVMで隔離され、ファイルパス、コマンド、HTTPリクエスト、MCPツール呼び出しがポリシーに照らして検査されます。
- 許可された要求はAgent

## 詳細

- 新機能は、Amazon Bedrock AgentCore runtimeがStrands Boxのサポートを開始したことです。
- Strands Boxは、Dogwoodで記述したポリシーによりAIエージェントの行動を制限するオープンソースのサンドボックスです。
- AgentCore CLIにより、Box上で動作するプロジェクトの作成、本番と同一ポリシーでのローカル検証、数コマンドでのデプロイが可能です。
- 各セッションは専用のmicroVMで隔離され、ファイルパス、コマンド、HTTPリクエスト、MCPツール呼び出しがポリシーに照らして検査されます。
- 許可された要求はAgentCore gatewayを経由し、認証情報はAgentCore identityから付与されるため、エージェントは認証情報を保持しません。
- 本番向けにはインターネット経路のないVPCへruntimeを配置でき、許可および拒否の判定はAmazon CloudWatch Logsに記録されます。
- 本更新は、手作業でのパッケージ化とAWSリソース設定を避けてStrands Boxをクラウド運用したい方に適しています。
- 本番エージェントに隔離とポリシー統制を求め、ローカルと本番で同一ポリシーを用いて検証したい開発者および運用担当者に有用です。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/)