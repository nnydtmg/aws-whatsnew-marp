---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon VPC SSE connectが一般提供開始、安全なネットワークアクセスを簡素化

Amazon Virtual Private Cloud (Amazon VPC) SSE connect helps secure network access

**What's New** | 2026-11-29T16:00:00

---

## 概要

- Amazon VPC SSE connectは、AWS Transit GatewayおよびAWS Cloud WANにSecurity Service Edge（SSE）サービスを組み込み、安全なアプリケーションアクセスを簡素化する新機能です。
- ネットワークの再設計やコネクタアプライアンスの管理が不要になり、数回のクリックで希望のSSEプロバイダーと連携できます。
- ローンチパートナーはCisco、Fortinet（プレビュー）、Netskope、Palo Alto Networks...

---

## 前提・背景

### これまでの課題

これまでSSEサービスをAWS環境に接続するには、ネットワークの再設計と追加コンポーネントの管理が必要でした。ユーザートラフィックをまずSSEプロバイダーのクラウドに送り、認証済みトラフィックをAWS環境へ戻す必要があり、コネクタアプライアンスを各VPCに配置する作業は数百から数千のVPCにまたがると運用負荷になっていました。SSE connectでは、SSEサービスがAWSネットワークに組み込まれるため、別クラウドへの往復やVPCごとのコネクタ管理が不要になります。

---

### 関連する最近の動向

- **Amazon Virtual Private Cloud (Amazon VPC) SSE connect helps secure network access**
  [詳細](https://aws.amazon.com/about-aws/w...

---

## 変更内容・新機能

AWSはAmazon VPC SSE connectを発表しました。これはAWS Transit GatewayおよびAWS Cloud WANで構築されたネットワークに対し、希望のSecurity Service Edge（SSE）プロバイダーのサービスを組み込み、安全なアプリケーションアクセスを簡素化する新機能です。

これまでSSEサービスをAWS環境に接続するには、ネットワークの再設計と追加コンポーネントの管理が必要でした。ユーザートラフィックをまずSSEプロバイダーのクラウドに送り、認証済みトラフィックをAWS環境へ戻す必要があり、コネクタアプライアンスを各VPCに配置する作業は数百から数千のVPCにまたがると運用負荷になっていました。SSE connectでは、SSEサービスがAWSネットワークに組み込まれるため、別クラウドへの往復やVPCごとのコネクタ管理が不要になります。

---

## まとめ

- Amazon Virtual Private Cloud (Amazon VPC) SSE connect helps secure network access について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-sse-connect-ga/)

### 関連情報

- [Amazon Virtual Private Cloud (Amazon VPC) SSE connect helps secure network access](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-sse-connect-ga/)
- [Amazon VPC SSE connect product page](https://aws.amazon.com/vpc/features/sse-connect/)