---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon S3 FilesがVPC外のエージェントからのマウントに対応

Amazon S3 Files now supports mounting from agents outside your VPC

**What's New** | 2026-11-29T20:05:00

---

## 概要

- VPC外のエージェントからAmazon S3 FilesおよびAmazon EFSをVPC設定なしでマウントできるようになり、Bedrock AgentCore RuntimeやLambda MicroVMsをご利用のお客様にとって共有ファイルストレージの導入がより簡単になりました。

---

## 前提・背景

### これまでの課題

Amazon S3 Filesのファイルシステムを、VPC外で実行されるエージェントからマウントできるようになりました。エージェントはAmazon S3のデータをファイルとして直接操作できます。多くのエージェントはAmazon Bedrock AgentCore RuntimeやAWS Lambda MicroVMs上のコンテナで実行され、デフォルトではVPCに接続されていません。以前はこれらのエージェントからファイルシステムをマウントするには、AgentCore RuntimeとLambda 

---

### 関連する最近の動向

- **File system configurations for AgentCore Runtime - Amazon Bedrock AgentCore**
  [詳細](https://docs.aws.amazon.co...

---

## 変更内容・新機能

Amazon S3 Filesのファイルシステムを、VPC外で実行されるエージェントからマウントできるようになりました。エージェントはAmazon S3のデータをファイルとして直接操作できます。多くのエージェントはAmazon Bedrock AgentCore RuntimeやAWS Lambda MicroVMs上のコンテナで実行され、デフォルトではVPCに接続されていません。以前はこれらのエージェントからファイルシステムをマウントするには、AgentCore RuntimeとLambda MicroVMにVPCアクセスを設定する必要がありました。今回、VPC設定なしでマウントできるようになり、Amazon EFSも同様に対応しています。アクセスはデフォルトでオフであり、許可したIAMロールとユーザーに限定されます。エージェントはファイルシステムと同じAWSリージョンにある必要があります。追加料金なしで、両サービスが利用可能なすべてのAWSリージョンで対応しています。

---

## まとめ

- Amazon S3 Files now supports mounting from agents outside your VPC について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/)

### 関連情報

- [File system configurations for AgentCore Runtime - Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-filesystem-configurations.html)
- [S3 Is Not a Filesystem (But Now There's One In Front of It)](https://www.lastweekinaws.com/blog/s3-is-not-a-filesystem-but-now-theres-one-in-front-of-it)
- [S3 Files Integration Patterns with Amazon Bedrock AgentCore Runtime](https://builder.aws.com/content/3EJceCKKEmAqdQrXSMsqwHZcMhW/s-files-integration-patterns-with-amazon-bedrock-agent-core-runtime)
- [Amazon S3 Files now supports mounting from agents outside your VPC](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/)