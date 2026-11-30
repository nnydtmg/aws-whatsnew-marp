# Amazon VPC SSE connectが一般提供開始、安全なネットワークアクセスを簡素化

Amazon Virtual Private Cloud (Amazon VPC) SSE connect helps secure network access

**カテゴリ:** What's New
**公開日:** 2026-11-29T16:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-sse-connect-ga/)

このページでは、AWS What's Newで発表された「Amazon Virtual Private Cloud (Amazon VPC) SSE connect helps secure network access」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon VPC SSE connectは、AWS Transit GatewayおよびAWS Cloud WANにSecurity Service Edge（SSE）サービスを組み込み、安全なアプリケーションアクセスを簡素化する新機能です。ネットワークの再設計やコネクタアプライアンスの管理が不要になり、数回のクリックで希望のSSEプロバイダーと連携できます。ローンチパートナーはCisco、Fortinet（プレビュー）、Netskope、Palo Alto Networks（プレビュー）、Versa Networksで、AWS Marketplaceから購読可能で、29のAWSリージョンで利用できます。

## このアップデートで何が変わったか

AWSはAmazon VPC SSE connectを発表しました。これはAWS Transit GatewayおよびAWS Cloud WANで構築されたネットワークに対し、希望のSecurity Service Edge（SSE）プロバイダーのサービスを組み込み、安全なアプリケーションアクセスを簡素化する新機能です。

これまでSSEサービスをAWS環境に接続するには、ネットワークの再設計と追加コンポーネントの管理が必要でした。ユーザートラフィックをまずSSEプロバイダーのクラウドに送り、認証済みトラフィックをAWS環境へ戻す必要があり、コネクタアプライアンスを各VPCに配置する作業は数百から数千のVPCにまたがると運用負荷になっていました。SSE connectでは、SSEサービスがAWSネットワークに組み込まれるため、別クラウドへの往復やVPCごとのコネクタ管理が不要になります。

## 対象ユーザー

これまでSSEサービスをAWS環境に接続するには、ネットワークの再設計と追加コンポーネントの管理が必要でした。ユーザートラフィックをまずSSEプロバイダーのクラウドに送り、認証済みトラフィックをAWS環境へ戻す必要があり、コネクタアプライアンスを各VPCに配置する作業は数百から数千のVPCにまたがると運用負荷になっていました。SSE connectでは、SSEサービスがAWSネットワークに組み込まれるため、別クラウドへの往復やVPCごとのコネクタ管理が不要になります。

## 詳細

AWSはAmazon VPC SSE connectを発表しました。これはAWS Transit GatewayおよびAWS Cloud WANで構築されたネットワークに対し、希望のSecurity Service Edge（SSE）プロバイダーのサービスを組み込み、安全なアプリケーションアクセスを簡素化する新機能です。

これまでSSEサービスをAWS環境に接続するには、ネットワークの再設計と追加コンポーネントの管理が必要でした。ユーザートラフィックをまずSSEプロバイダーのクラウドに送り、認証済みトラフィックをAWS環境へ戻す必要があり、コネクタアプライアンスを各VPCに配置する作業は数百から数千のVPCにまたがると運用負荷になっていました。SSE connectでは、SSEサービスがAWSネットワークに組み込まれるため、別クラウドへの往復やVPCごとのコネクタ管理が不要になります。

Transit GatewayまたはCloud WANで統合されたネットワークに対し、SSE connectはアプリケーションがどこで実行されていても一元的なアクセス管理を提供します。AWS Site-to-Site VPN、AWS Direct Connect、AWS Interconnect – multicloud、AWS Interconnect – last mileによりオンプレミスデータセンター、他クラウド、支店へ拡張できます。SSEプロバイダーがユーザーを認証した後、認可されたトラフィックはTransit GatewayまたはCloud WANがそのファブリック経由で非AWSの宛先へルーティングします。公開アプリケーションやSaaSへのトラフィックは、SSEプロバイダーが主要SaaS・コンテンツプロバイダーとのAWS直接ピアリングを利用します。

ローンチパートナーはCisco、Fortinet（プレビュー）、Netskope、Palo Alto Networks（プレビュー）、Versa Networksです。AWS Marketplaceから購読でき、29のAWSリージョンで利用可能なマネージド機能です。プロダクトページ：https://aws.amazon.com/vpc/features/sse-connect/ ユーザーガイド：https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html 価格：https://aws.amazon.com/vpc/pricing/

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-sse-connect-ga/)