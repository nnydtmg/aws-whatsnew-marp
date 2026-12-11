---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon CloudFront VPCオリジンがTLSリスナー付きNLBをサポート

Amazon CloudFront VPC origins now support NLBs with TLS listeners

**What's New** | 2026-12-10T05:30:00

---

## 概要

- Amazon CloudFrontはTLSリスナー付きNLBをVPCオリジンとしてサポートし、プライベートサブネットのNLBを公開せずに接続できるようになりました。
- 本機能は攻撃対象領域の削減とセキュリティ管理の簡素化を求めるお客様に適しています。

---

## 前提・背景

### これまでの課題

-新機能は、Amazon CloudFrontがTLSリスナー付きのNetwork Load BalancerをVPCオリジンとしてサポートすることです。
- TLSを終端するNLBをプライベートサブネットに配置したまま、インターネットに公開せずにCloudFrontへ接続できます。
- レイヤー4でTLSを終端するアプリケーションにもVPCオリジンが拡張されます。
- NLBが証明書管理と復号を担当し、バックエンドターゲットの代わりに処理します。
- 以前はTCPリスナーのみ対応であり、TLS

---

### 関連する最近の動向

- **CloudFront dual-stack VPC origins: IPv6 to private origins, with caveats**
  [詳細](https://dev.to/fernando_azeve...

---

## 変更内容・新機能

-新機能は、Amazon CloudFrontがTLSリスナー付きのNetwork Load BalancerをVPCオリジンとしてサポートすることです。
- TLSを終端するNLBをプライベートサブネットに配置したまま、インターネットに公開せずにCloudFrontへ接続できます。
- レイヤー4でTLSを終端するアプリケーションにもVPCオリジンが拡張されます。
- NLBが証明書管理と復号を担当し、バックエンドターゲットの代わりに処理します。
- 以前はTCPリスナーのみ対応であり、TLS終端時はパブリックサブネットへの配置が必要でした。
- 追加費用は発生いたしません。
- 本アップデートは、レイヤー4でTLSを終端するアプリケーションをご利用のお客様に適しています。
- CloudFrontを唯一の入口とし、攻撃対象領域の削減とセキュリティ管理の簡素化を望むお客様にも適しています。

---

## 効果・メリット

- -新機能は、Amazon CloudFrontがTLSリスナー付きのNetwork Load BalancerをVPCオリジンとしてサポートすることです。
- - TLSを終端するNLBをプライベートサブネットに配置したまま、インターネットに公開せずにCloudFrontへ接続できます。
- - レイヤー4でTLSを終端するアプリケーションにもVPCオリジンが拡張されます。

---

## まとめ

- Amazon CloudFront VPC origins now support NLBs with TLS listeners について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/)

### 関連情報

- [CloudFront dual-stack VPC origins: IPv6 to private origins, with caveats](https://dev.to/fernando_azevedo_6844e930/cloudfront-dual-stack-vpc-origins-ipv6-to-private-origins-with-caveats-1bj0)
- [CloudFront VPC origins add dual-stack IPv6, but private subnets still need IPv4](https://puppyip.com/en/resources/cloudfront-vpc-origins-dualstack-ipv6-guide)
- [CloudFront VPC Origins: Integrating Private API Gateway](https://dev.to/frankpimienta/cloudfront-vpc-origins-integrating-private-api-gateway-18n3)
- [How AWS grew the private origin path](https://winaddons.com/aws-cloudfront-outage-azure-front-door-pattern)