---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Network Firewallがコンテナ属性フィルターに論理演算子を追加

AWS Network Firewall adds logical operators for container attribute filters

**What's New** | 2026-12-14T08:00:00

---

## 概要

- AWS Network Firewallはコンテナ属性フィルターに論理演算子を追加し、Amazon EKSおよびAmazon ECSをご利用のお客様がより少ないコンテナアソシエーションでポリシーを管理できるようになりました。

---

## 前提・背景

### 関連する最近の動向

- **AWS Network Firewall でコンテナ属性フィルターのワイルドカードが利用可能に - AWS**
  AWS Network Firewall でコンテナ属性フィルターのワイルドカードが利用可能に 投稿日: 2026年10月8日 AWS Network Firewall で、Amazon Elasti...
  [詳細](https://aws.amazon.com/jp/about-aws/whats-new/2026/10/aws-network-firewall-container-attributes-wildcard)

- **AWS Network Firewall now supports container attribute-based inspection for Amazon EKS and Amazon ECS ...

---

## 変更内容・新機能

- 新機能は、コンテナ属性ベース検査フィルターへのORおよびNOT論理演算子の追加です。
- Amazon EKSおよびAmazon ECS向けの検査フィルターでご利用いただけます。
- 複数の条件を1つのコンテナアソシエーションにまとめられるようになりました。
- この更新は、コンテナ環境でAWS Network Firewallをご利用のお客様に適しています。
- ファイアウォールポリシーの管理を簡素化し、カバレッジを一貫させたい方に役立ちます。

---

## まとめ

- AWS Network Firewall adds logical operators for container attribute filters について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/network-firewall-logical-operators/)

### 関連情報

- [AWS Network Firewall でコンテナ属性フィルターのワイルドカードが利用可能に - AWS](https://aws.amazon.com/jp/about-aws/whats-new/2026/10/aws-network-firewall-container-attributes-wildcard)
- [AWS Network Firewall now supports container attribute-based inspection for Amazon EKS and Amazon ECS - AWS](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-network-firewall-container-attributes-referencing)
- [AWS Network Firewall now supports container attribute-based inspection for Amazon EKS and Amazon ECS | The AWS News Feed](https://aws-news.com/article/2026-07-01-aws-network-firewall-now-supports-container-attribute-based-inspection-for-amazon-eks-and-amazon-ecs)
- [AWS Network Firewall adds wildcard support for container attribute filters - AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-network-firewall-container-attributes-wildcard)
- [[Feature Request]: New Resource: `aws_networkfirewall_container_association` · Issue #49081 · hashicorp/terraform-provider-aws · GitHub](https://github.com/hashicorp/terraform-provider-aws/issues/49081)