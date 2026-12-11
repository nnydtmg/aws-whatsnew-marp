# Amazon CloudFront VPCオリジンがTLSリスナー付きNLBをサポート

Amazon CloudFront VPC origins now support NLBs with TLS listeners

**カテゴリ:** What's New
**公開日:** 2026-12-10T05:30:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/)

このページでは、AWS What's Newで発表された「Amazon CloudFront VPC origins now support NLBs with TLS listeners」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon CloudFrontはTLSリスナー付きNLBをVPCオリジンとしてサポートし、プライベートサブネットのNLBを公開せずに接続できるようになりました。本機能は攻撃対象領域の削減とセキュリティ管理の簡素化を求めるお客様に適しています。

## このアップデートで何が変わったか

-新機能は、Amazon CloudFrontがTLSリスナー付きのNetwork Load BalancerをVPCオリジンとしてサポートすることです。
- TLSを終端するNLBをプライベートサブネットに配置したまま、インターネットに公開せずにCloudFrontへ接続できます。
- レイヤー4でTLSを終端するアプリケーションにもVPCオリジンが拡張されます。
- NLBが証明書管理と復号を担当し、バックエンドターゲットの代わりに処理します。
- 以前はTCPリスナーのみ対応であり、TLS終端時はパブリックサブネットへの配置が必要でした。
- 追加費用は発生いたしません。
- 本アップデートは、レイヤー4でTLSを終端するアプリケーションをご利用のお客様に適しています。
- CloudFrontを唯一の入口とし、攻撃対象領域の削減とセキュリティ管理の簡素化を望むお客様にも適しています。

## 対象ユーザー

-新機能は、Amazon CloudFrontがTLSリスナー付きのNetwork Load BalancerをVPCオリジンとしてサポートすることです。
- TLSを終端するNLBをプライベートサブネットに配置したまま、インターネットに公開せずにCloudFrontへ接続できます。
- レイヤー4でTLSを終端するアプリケーションにもVPCオリジンが拡張されます。
- NLBが証明書管理と復号を担当し、バックエンドターゲットの代わりに処理します。
- 以前はTCPリスナーのみ対応であり、TLS終端時はパブリックサブネットへの配置が必要でした。
- 追加費用は発生いたしません。
- 本アップデ

## 詳細

-新機能は、Amazon CloudFrontがTLSリスナー付きのNetwork Load BalancerをVPCオリジンとしてサポートすることです。
- TLSを終端するNLBをプライベートサブネットに配置したまま、インターネットに公開せずにCloudFrontへ接続できます。
- レイヤー4でTLSを終端するアプリケーションにもVPCオリジンが拡張されます。
- NLBが証明書管理と復号を担当し、バックエンドターゲットの代わりに処理します。
- 以前はTCPリスナーのみ対応であり、TLS終端時はパブリックサブネットへの配置が必要でした。
- 追加費用は発生いたしません。
- 本アップデートは、レイヤー4でTLSを終端するアプリケーションをご利用のお客様に適しています。
- CloudFrontを唯一の入口とし、攻撃対象領域の削減とセキュリティ管理の簡素化を望むお客様にも適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/)