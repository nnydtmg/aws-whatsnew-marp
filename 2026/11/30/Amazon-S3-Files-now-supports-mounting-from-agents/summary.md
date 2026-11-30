# Amazon S3 FilesがVPC外のエージェントからのマウントに対応

Amazon S3 Files now supports mounting from agents outside your VPC

**カテゴリ:** What's New
**公開日:** 2026-11-29T20:05:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/)

このページでは、AWS What's Newで発表された「Amazon S3 Files now supports mounting from agents outside your VPC」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

VPC外のエージェントからAmazon S3 FilesおよびAmazon EFSをVPC設定なしでマウントできるようになり、Bedrock AgentCore RuntimeやLambda MicroVMsをご利用のお客様にとって共有ファイルストレージの導入がより簡単になりました。

## このアップデートで何が変わったか

Amazon S3 Filesのファイルシステムを、VPC外で実行されるエージェントからマウントできるようになりました。エージェントはAmazon S3のデータをファイルとして直接操作できます。多くのエージェントはAmazon Bedrock AgentCore RuntimeやAWS Lambda MicroVMs上のコンテナで実行され、デフォルトではVPCに接続されていません。以前はこれらのエージェントからファイルシステムをマウントするには、AgentCore RuntimeとLambda MicroVMにVPCアクセスを設定する必要がありました。今回、VPC設定なしでマウントできるようになり、Amazon EFSも同様に対応しています。アクセスはデフォルトでオフであり、許可したIAMロールとユーザーに限定されます。エージェントはファイルシステムと同じAWSリージョンにある必要があります。追加料金なしで、両サービスが利用可能なすべてのAWSリージョンで対応しています。

## 対象ユーザー

Amazon S3 Filesのファイルシステムを、VPC外で実行されるエージェントからマウントできるようになりました。エージェントはAmazon S3のデータをファイルとして直接操作できます。多くのエージェントはAmazon Bedrock AgentCore RuntimeやAWS Lambda MicroVMs上のコンテナで実行され、デフォルトではVPCに接続されていません。以前はこれらのエージェントからファイルシステムをマウントするには、AgentCore RuntimeとLambda MicroVMにVPCアクセスを設定する必要がありました。今回、VPC設定なしでマウントできるように

## 詳細

Amazon S3 Filesのファイルシステムを、VPC外で実行されるエージェントからマウントできるようになりました。エージェントはAmazon S3のデータをファイルとして直接操作できます。多くのエージェントはAmazon Bedrock AgentCore RuntimeやAWS Lambda MicroVMs上のコンテナで実行され、デフォルトではVPCに接続されていません。以前はこれらのエージェントからファイルシステムをマウントするには、AgentCore RuntimeとLambda MicroVMにVPCアクセスを設定する必要がありました。今回、VPC設定なしでマウントできるようになり、Amazon EFSも同様に対応しています。アクセスはデフォルトでオフであり、許可したIAMロールとユーザーに限定されます。エージェントはファイルシステムと同じAWSリージョンにある必要があります。追加料金なしで、両サービスが利用可能なすべてのAWSリージョンで対応しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/)