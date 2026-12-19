---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon VPC IPAMポリシーがNLBのパブリックIPv4アドレス管理に対応

Amazon VPC IPAM policies now support Network Load Balancers

**What's New** | 2026\-12\-18T08:00:00

---

## 概要

- Amazon VPC IPAMポリシーがNetwork Load Balancerに対応し、インターネット向けNLBのパブリックIPv4アドレスを一元管理できるようになりました。
- 本機能は、IP割り当てを集中管理したいネットワーク管理者に適しております。

---

## 前提・背景

### 関連する最近の動向

- **Amazon VPC IPAM policies now support automated internet firewall and AWS Lambda Web Functions and MicroVMs \- AWS**
  Amazon VPC IPAM policies now support automated internet firewall and AWS Lambda Web Functions and Mi...
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/11/vpc-ipam-policies-firewall-lambda)

- **AWS NLB Listener Rules: Route IPv4 and IPv6 Without Split Sta...

---

## 変更内容・新機能

- 新機能は、Amazon VPC IPAMポリシーがインターネット向けNetwork Load Balancerで使用するパブリックIPv4アドレスを制御できることです。
- ネットワーク管理者は、AWSアカウントおよびAWSリージョン全体でNLBのIP割り当て戦略を一元的に設定および適用できます。
- 本アップデートは、パブリックIPの割り当てルールを中央で定義したいネットワーク管理者に適しております。
- また、承認済みアドレスでNLBを運用し、ネットワークおよびセキュリティ管理を簡素化したい組織に適しております。

---

## まとめ

- Amazon VPC IPAM policies now support Network Load Balancers について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-ipam-policies-support-nlb/)

### 関連情報

- [Amazon VPC IPAM policies now support automated internet firewall and AWS Lambda Web Functions and MicroVMs \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/vpc-ipam-policies-firewall-lambda)
- [AWS NLB Listener Rules: Route IPv4 and IPv6 Without Split Stacks](https://metrotechs.io/news/aws-network-load-balancer-listener-rules-ipv6-ipv4-routing)
- [Amazon VPC IPAM policies now support automated internet firewall and AWS Lambda Web Functions and MicroVMs \| The AWS News Feed](https://aws-news.com/article/2026-11-21-amazon-vpc-ipam-policies-now-support-automated-internet-firewall-and-aws-lambda-web-functions-and-microvms)
- [Defining a public IPv4 allocation strategy with IPAM policies \- Amazon Virtual Private Cloud](https://docs.aws.amazon.com/vpc/latest/ipam/define-public-ipv4-allocation-strategy-with-ipam-policies.html)
- [AWS IPAM Allocation Tags \| Brander Group \| Buy IP Addresses &amp; Sell IPv4](https://brandergroup.net/2026/07/aws-ipam-allocation-tags)