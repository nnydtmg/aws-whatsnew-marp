# AWS Transit Gatewayでポリシーベースルーティングが一般提供開始

AWS announces general availability of Policy-Based Routing on AWS Transit Gateway

**カテゴリ:** What's New
**公開日:** 2026-12-14T18:23:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-transit-gateway-policy-based-routing/)

このページでは、AWS What's Newで発表された「AWS announces general availability of Policy-Based Routing on AWS Transit Gateway」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Transit Gatewayでポリシーベースルーティングが一般提供されました。ネットワーク管理者やセキュリティアーキテクトの皆様が、追加インフラなしできめ細かなトラフィック制御を行えるようになります。

## このアップデートで何が変わったか

AWS Transit Gateway で Policy-Based Routing (PBR) が一般提供されました。送信元・宛先IPアドレス、ポート、プロトコルに基づくきめ細かな転送制御が可能です。ポリシーテーブルをTransit Gatewayアタッチメントに関連付け、順序付きルールで最初に一致した経路へ転送します。以前はトラフィックステアリングやワークロード分離に複数VPC構成と追加のルーティングホップが必要でしたが、PBRにより追加インフラなしでインライン制御が可能になります。機密ワークロードをAWS Network Firewallやサードパーティ検査装置へステアりング、ソース/ポート/プロトコルに応じてAWS Direct ConnectまたはAWS VPN経路を選択、生産/開発環境を別ルーティングドメインに分離して横方向移動を制限できます。AWS GovCloud (US-East)およびAWS GovCloud (US-West)で利用可能。コンソール、CLI、SDKで設定可能。標準のTransit Gateway料金以外の追加料金はありません。ネットワーク管理者、セ

## 対象ユーザー

AWS Transit Gateway で Policy-Based Routing (PBR) が一般提供されました。送信元・宛先IPアドレス、ポート、プロトコルに基づくきめ細かな転送制御が可能です。ポリシーテーブルをTransit Gatewayアタッチメントに関連付け、順序付きルールで最初に一致した経路へ転送します。以前はトラフィックステアリングやワークロード分離に複数VPC構成と追加のルーティングホップが必要でしたが、PBRにより追加インフラなしでインライン制御が可能になります。機密ワークロードをAWS Network Firewallやサードパーティ検査装置へステアりング、ソース/ポ

## 詳細

AWS Transit Gateway で Policy-Based Routing (PBR) が一般提供されました。送信元・宛先IPアドレス、ポート、プロトコルに基づくきめ細かな転送制御が可能です。ポリシーテーブルをTransit Gatewayアタッチメントに関連付け、順序付きルールで最初に一致した経路へ転送します。以前はトラフィックステアリングやワークロード分離に複数VPC構成と追加のルーティングホップが必要でしたが、PBRにより追加インフラなしでインライン制御が可能になります。機密ワークロードをAWS Network Firewallやサードパーティ検査装置へステアりング、ソース/ポート/プロトコルに応じてAWS Direct ConnectまたはAWS VPN経路を選択、生産/開発環境を別ルーティングドメインに分離して横方向移動を制限できます。AWS GovCloud (US-East)およびAWS GovCloud (US-West)で利用可能。コンソール、CLI、SDKで設定可能。標準のTransit Gateway料金以外の追加料金はありません。ネットワーク管理者、セキュリティアーキテクト、エンタープライズネットワークチーム向けの機能です。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-transit-gateway-policy-based-routing/)