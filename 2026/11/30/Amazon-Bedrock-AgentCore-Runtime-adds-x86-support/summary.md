# Amazon Bedrock AgentCore Runtime が x86 をサポート

Amazon Bedrock AgentCore Runtime adds x86 support

**カテゴリ:** What's New
**公開日:** 2026-11-29T16:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/)

このページでは、AWS What's Newで発表された「Amazon Bedrock AgentCore Runtime adds x86 support」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Bedrock AgentCore Runtime v2は x86 対応とリソース拡充、S3 マウントを追加しました。本更新は、x86 ネイティブコードに依存するチームがエージェントを変更なく実行できるようにするものです。

## このアップデートで何が変わったか

ビルドウォームアップフックにより、全セッションで必要な資源を事前ロードしてウォームな状態でセッションを開始できます。セッションあたり最大 8 vCPU と 32 GB メモリ、最大 10 GB のコンテナイメージが利用可能になりました。Amazon S3 バケットを Mountpoint for Amazon S3 でマウントするか、Amazon S3 Files ファイルシステムを VPC 設定なしでマウントできるようになり、S3 上のデータをファイルとして直接扱えます。VPC 外からの S3 Files アクセスはデフォルトでオフで、許可した IAM ロールとユーザーに限定されます。エージェントはファイルシステムと同じ AWS リージョンにある必要があります。

開発者は CreateAgentRuntime / UpdateAgentRuntime API、AgentCore CLI、または AWS Management Console でエージェントを作成・更新する際に x86 を選択できます。x86 サポートは AgentCore Runtime v2 の対応 AWS リージ

## 対象ユーザー

Amazon Bedrock AgentCore Runtime v2 が x86（x86_64）向けに構築されたエージェントの実行をサポート。これまで Runtime 上のエージェントは ARM64 で動かす必要があり、コンパイル済みライブラリやベンダー済みバイナリ、ARM64 ビルドがないツールなど x86 ネイティブコードに依存するチームは、デプロイ前にクロスコンパイルと再検証が必要でした。それらのエージェントは今後、変更なくそのまま実行できます。ハードウェア雑離された microVM セッションと一貫したコールドスタート時間も他の Runtime v2 エージェントと同様です。

## 詳細

Amazon Bedrock AgentCore Runtime v2 が x86（x86_64）向けに構築されたエージェントの実行をサポート。これまで Runtime 上のエージェントは ARM64 で動かす必要があり、コンパイル済みライブラリやベンダー済みバイナリ、ARM64 ビルドがないツールなど x86 ネイティブコードに依存するチームは、デプロイ前にクロスコンパイルと再検証が必要でした。それらのエージェントは今後、変更なくそのまま実行できます。ハードウェア雑離された microVM セッションと一貫したコールドスタート時間も他の Runtime v2 エージェントと同様です。

ビルドウォームアップフックにより、全セッションで必要な資源を事前ロードしてウォームな状態でセッションを開始できます。セッションあたり最大 8 vCPU と 32 GB メモリ、最大 10 GB のコンテナイメージが利用可能になりました。Amazon S3 バケットを Mountpoint for Amazon S3 でマウントするか、Amazon S3 Files ファイルシステムを VPC 設定なしでマウントできるようになり、S3 上のデータをファイルとして直接扱えます。VPC 外からの S3 Files アクセスはデフォルトでオフで、許可した IAM ロールとユーザーに限定されます。エージェントはファイルシステムと同じ AWS リージョンにある必要があります。

開発者は CreateAgentRuntime / UpdateAgentRuntime API、AgentCore CLI、または AWS Management Console でエージェントを作成・更新する際に x86 を選択できます。x86 サポートは AgentCore Runtime v2 の対応 AWS リージョンで利用可能です。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/)