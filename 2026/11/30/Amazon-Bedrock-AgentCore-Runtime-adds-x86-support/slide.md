---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Bedrock AgentCore Runtime が x86 をサポート

Amazon Bedrock AgentCore Runtime adds x86 support

**What's New** | 2026-11-29T16:00:00

---

## 概要

- Amazon Bedrock AgentCore Runtime v2は x86 対応とリソース拡充、S3 マウントを追加しました。
- 本更新は、x86 ネイティブコードに依存するチームがエージェントを変更なく実行できるようにするものです。

---

## 前提・背景

### これまでの課題

Amazon Bedrock AgentCore Runtime v2 が x86（x86_64）向けに構築されたエージェントの実行をサポート。これまで Runtime 上のエージェントは ARM64 で動かす必要があり、コンパイル済みライブラリやベンダー済みバイナリ、ARM64 ビルドがないツールなど x86 ネイティブコードに依存するチームは、デプロイ前にクロスコンパイルと再検証が必要でした。それらのエージェントは今後、変更なくそのまま実行できます。ハードウェア雑離された microVM セ

---

### 関連する最近の動向

- **The new AgentCore runtime: Elastic, optimized, and consistently fast starts | Artificial Intelligence**
  [詳細](...

---

## 変更内容・新機能

ビルドウォームアップフックにより、全セッションで必要な資源を事前ロードしてウォームな状態でセッションを開始できます。セッションあたり最大 8 vCPU と 32 GB メモリ、最大 10 GB のコンテナイメージが利用可能になりました。Amazon S3 バケットを Mountpoint for Amazon S3 でマウントするか、Amazon S3 Files ファイルシステムを VPC 設定なしでマウントできるようになり、S3 上のデータをファイルとして直接扱えます。VPC 外からの S3 Files アクセスはデフォルトでオフで、許可した IAM ロールとユーザーに限定されます。エージェントはファイルシステムと同じ AWS リージョンにある必要があります。

開発者は CreateAgentRuntime / UpdateAgentRuntime API、AgentCore CLI、または AWS Management Console でエージェントを作成・更新する際に x86 を選択できます。x86 サポートは AgentCore Runtime v2 の対応 AWS リージ

---

## まとめ

- Amazon Bedrock AgentCore Runtime adds x86 support について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/)

### 関連情報

- [The new AgentCore runtime: Elastic, optimized, and consistently fast starts | Artificial Intelligence](https://aws.amazon.com/blogs/machine-learning/the-new-agentcore-runtime-elastic-optimized-and-consistently-fast-starts)
- [Troubleshoot AgentCore Runtime - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-troubleshooting.html)
- [AWS Makes Its Next-Generation AgentCore Runtime the Default](https://worksflow.ai/blog/aws-agentcore-next-generation-runtime)
- [AgentCore Runtime V2: 2s Starts, 8 vCPU, Scale to Zero | explainx.ai Blog](https://explainx.ai/blog/aws-bedrock-agentcore-runtime-next-generation-november-2026)