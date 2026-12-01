---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon EKS が IAM のエージェントおよびワークロードアイデンティティをサポート（プレビュー）

Amazon EKS announces support for agent and workload identity (Preview)

**What's New** | 2026-12-01T08:00:00

---

## 概要

- Amazon EKSはプレビューとしてIAMのエージェントおよびワークロードアイデンティティをサポートし、各ワークロードに検証可能な独自のアイデンティティを付与いたします。
- 本機能は、特定ワークロードへのアクセス制御と監査を必要とするご利用者様に適しております。
- IAMロールはPodがAWS内でアクセスできる対象を制御しますが、EKS Pod Identityは各エージェントまたはワークロードに検証可能な独自のアイデンティティを付与します。
- このアイデンティティは使用するロールに...

---

## 前提・背景

### 関連する最近の動向

- **Amazon EKS announces support for agent and workload identity (Preview) - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/)

- **IRSA vs Pod Identity: Rethinking Workload Identity in Amazon EKS**
  [詳細](https://builder.aws.com/content/3B76CLg0IEmLTN9gdnThnVmykm5/irsa-vs-pod-identity-rethinking-workload-identity-in-amazon-eks)

-...

---

## 変更内容・新機能

Amazon EKSは、AWS IAMのエージェントおよびワークロードアイデンティティのサポートをプレビューで発表いたしました。各エージェントまたはワークロードに検証可能な独自のアイデンティティが付与され、使用するロールにかかわらずワークロードに紐づきます。アイデンティティはSPIFFE標準に準拠しており、短命のJWTおよびX.509証明書が自動的に更新されます。ビジネスコンテキストに沿った任意の名前でアイデンティティを定義できます。AWSはAmazon EKSがリクエスト元のPodを検証した後にのみアイデンティティを発行します。ワークロードは短命のJWTおよびX.509証明書を受け取り、自動更新されます。これらはAWS内のアイデンティティベースアクセス制御、ワークロード間の相互認証、シークレットを保存せずに自社APIやサードパーティサービスへの認証に利用できます。開始するにはIAMでエージェントおよびワークロードアイデンティティを設定し、Amazon EKSコンソール、AWS CLI、Amazon EKS API、またはAWS CloudFormationでEKS Pod Ident

---

## まとめ

- Amazon EKS announces support for agent and workload identity (Preview) について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/)

### 関連情報

- [Amazon EKS announces support for agent and workload identity (Preview) - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/)
- [IRSA vs Pod Identity: Rethinking Workload Identity in Amazon EKS](https://builder.aws.com/content/3B76CLg0IEmLTN9gdnThnVmykm5/irsa-vs-pod-identity-rethinking-workload-identity-in-amazon-eks)
- [Amazon EKS Pod Identity: Complete Guide](https://computingforgeeks.com/amazon-eks-pod-identity-complete-guide)
- [SPIFFE vs Entra vs AWS IAM for AI agents](https://docs.promptise.com/blog/spiffe-vs-entra-vs-aws-iam-for-ai-agents)