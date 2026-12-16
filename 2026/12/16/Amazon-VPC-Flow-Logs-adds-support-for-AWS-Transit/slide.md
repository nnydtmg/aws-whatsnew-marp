---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon VPC Flow LogsがTransit Gateway NAT・ルーティングポリシーに対応

Amazon VPC Flow Logs adds support for AWS Transit Gateway NAT, routing policy, and firewall context

**What's New** | 2026-12-15T08:00:00

---

## 概要

- Amazon VPCフローログは、Transit GatewayのNAT、ルーティングポリシー、ファイアウォールコンテキストを可視化する新しいフィールドを追加し、接続問題のトラブルシューティングを迅速化いたします。

---

## 前提・背景

### 関連する最近の動向

- **WS Transit Gateway Explained (2026): Hands-On Tutorial + Every New Feature**
  [詳細](https://www.youtube.com/watch?v=8O_Vf49JWa8)

- **AWS Overlapping CIDR Fix: Transit Gateway 1:1 NAT Setup**
  [詳細](https://www.logeshwaran.org/2026/10/aws-overlapping-cidr-transit-gateway.html)

- **Introducing context-aware rules for AWS Network Firewall**
  [詳細](https://aws.amazon.com/blogs/sec...

---

## 変更内容・新機能

- Amazon VPCフローログは、AWS Transit Gatewayの1対1NAT、ポリシーベースルーティング、ファイアウォールコンテキスト共有に対応する4つの新しいフィールドを追加いたしました。
- 2つのフィールドはNAT変換後のアドレスを表示し、1つはポリシールール不一致によるドロップパケット数を記録し、1つはファイアウォールへ送信されたソースコンテキストを記録いたします。
- 本更新は、Transit Gatewayネットワークの運用とトラブルシューティングを行うお客様に適しております。
- 重複ネットワーク、ルーティングポリシー、ファイアウォール判断を迅速に調査したい運用担当者の皆様に役立ちます。

---

## まとめ

- Amazon VPC Flow Logs adds support for AWS Transit Gateway NAT, routing policy, and firewall context について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-flow-logs-tgw-nat-routing-firewall/)

### 関連情報

- [WS Transit Gateway Explained (2026): Hands-On Tutorial + Every New Feature](https://www.youtube.com/watch?v=8O_Vf49JWa8)
- [AWS Overlapping CIDR Fix: Transit Gateway 1:1 NAT Setup](https://www.logeshwaran.org/2026/10/aws-overlapping-cidr-transit-gateway.html)
- [Introducing context-aware rules for AWS Network Firewall](https://aws.amazon.com/blogs/security/introducing-context-aware-rules-for-aws-network-firewall)
- [AWS Transit Gateway | Networking & Content Delivery](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-transit-gateway)