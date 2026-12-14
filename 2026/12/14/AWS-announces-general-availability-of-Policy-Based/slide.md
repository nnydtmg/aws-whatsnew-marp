---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Transit Gatewayでポリシーベースルーティングが一般提供開始

AWS announces general availability of Policy-Based Routing on AWS Transit Gateway

**What's New** | 2026-12-14T18:23:00

---

## 概要

- AWS Transit Gatewayでポリシーベースルーティングが一般提供されました。
- ネットワーク管理者やセキュリティアーキテクトの皆様が、追加インフラなしできめ細かなトラフィック制御を行えるようになります。

---

## 前提・背景

### これまでの課題

AWS Transit Gateway で Policy-Based Routing (PBR) が一般提供されました。送信元・宛先IPアドレス、ポート、プロトコルに基づくきめ細かな転送制御が可能です。ポリシーテーブルをTransit Gatewayアタッチメントに関連付け、順序付きルールで最初に一致した経路へ転送します。以前はトラフィックステアリングやワークロード分離に複数VPC構成と追加のルーティングホップが必要でしたが、PBRにより追加インフラなしでインライン制御が可能になります。機密ワー

---

### 関連する最近の動向

- **AWS Transit Gateway - From Your VPN to Policy-Based Routing**
  [詳細](https://www.techreformers.com/aws-transit-...

---

## 変更内容・新機能

AWS Transit Gateway で Policy-Based Routing (PBR) が一般提供されました。送信元・宛先IPアドレス、ポート、プロトコルに基づくきめ細かな転送制御が可能です。ポリシーテーブルをTransit Gatewayアタッチメントに関連付け、順序付きルールで最初に一致した経路へ転送します。以前はトラフィックステアリングやワークロード分離に複数VPC構成と追加のルーティングホップが必要でしたが、PBRにより追加インフラなしでインライン制御が可能になります。機密ワークロードをAWS Network Firewallやサードパーティ検査装置へステアりング、ソース/ポート/プロトコルに応じてAWS Direct ConnectまたはAWS VPN経路を選択、生産/開発環境を別ルーティングドメインに分離して横方向移動を制限できます。AWS GovCloud (US-East)およびAWS GovCloud (US-West)で利用可能。コンソール、CLI、SDKで設定可能。標準のTransit Gateway料金以外の追加料金はありません。ネットワーク管理者、セ

---

## まとめ

- AWS announces general availability of Policy-Based Routing on AWS Transit Gateway について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-transit-gateway-policy-based-routing/)

### 関連情報

- [AWS Transit Gateway - From Your VPN to Policy-Based Routing](https://www.techreformers.com/aws-transit-gateway-explained-from-your-first-vpn-to-policy-based-routing)
- [Trying Out Policy-Based Routing (PBR), a New Feature of Transit Gateway | DevelopersIO](https://dev.classmethod.jp/en/articles/tgw-policy-based-routing-route-table-selection)
- [AWS Transit Gateway Policy-Based Routing: Implementation and Migration Guide](https://www.bitslovers.com/aws-transit-gateway-policy-based-routing)
- [Document history for transit gateways - Amazon VPC](https://docs.aws.amazon.com/vpc/latest/tgw/doc-history.html)