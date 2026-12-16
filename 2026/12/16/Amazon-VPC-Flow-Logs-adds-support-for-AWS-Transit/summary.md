# Amazon VPC Flow LogsがTransit Gateway NAT・ルーティングポリシーに対応

Amazon VPC Flow Logs adds support for AWS Transit Gateway NAT, routing policy, and firewall context

**カテゴリ:** What's New
**公開日:** 2026-12-15T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-flow-logs-tgw-nat-routing-firewall/)

このページでは、AWS What's Newで発表された「Amazon VPC Flow Logs adds support for AWS Transit Gateway NAT, routing policy, and firewall context」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon VPCフローログは、Transit GatewayのNAT、ルーティングポリシー、ファイアウォールコンテキストを可視化する新しいフィールドを追加し、接続問題のトラブルシューティングを迅速化いたします。

## このアップデートで何が変わったか

- Amazon VPCフローログは、AWS Transit Gatewayの1対1NAT、ポリシーベースルーティング、ファイアウォールコンテキスト共有に対応する4つの新しいフィールドを追加いたしました。
- 2つのフィールドはNAT変換後のアドレスを表示し、1つはポリシールール不一致によるドロップパケット数を記録し、1つはファイアウォールへ送信されたソースコンテキストを記録いたします。
- 本更新は、Transit Gatewayネットワークの運用とトラブルシューティングを行うお客様に適しております。
- 重複ネットワーク、ルーティングポリシー、ファイアウォール判断を迅速に調査したい運用担当者の皆様に役立ちます。

## 詳細

- Amazon VPCフローログは、AWS Transit Gatewayの1対1NAT、ポリシーベースルーティング、ファイアウォールコンテキスト共有に対応する4つの新しいフィールドを追加いたしました。
- 2つのフィールドはNAT変換後のアドレスを表示し、1つはポリシールール不一致によるドロップパケット数を記録し、1つはファイアウォールへ送信されたソースコンテキストを記録いたします。
- 本更新は、Transit Gatewayネットワークの運用とトラブルシューティングを行うお客様に適しております。
- 重複ネットワーク、ルーティングポリシー、ファイアウォール判断を迅速に調査したい運用担当者の皆様に役立ちます。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-flow-logs-tgw-nat-routing-firewall/)