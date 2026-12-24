---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Continuumのペネトレーションテストがポスト量子TLSチェックに対応

AWS Continuum for penetration testing now includes post\-quantum TLS checks

**What's New** | 2026\-12\-16T22:37:00

---

## 概要

- AWS Continuumのペネトレーションテストに、ポスト量子TLS鍵交換の対応状況を確認するチェックが追加されました。
- セキュリティチームは、更新が必要なHTTPSエンドポイントを情報レベルの検出結果として把握できます。

---

## 前提・背景

### 関連する最近の動向

- **Inside the new architecture behind AWS Continuum for Penetration Testing \| AWS Security Blog**
  Inside the new architecture behind AWS Continuum for Penetration Testing In early 2026, Amazon Web S...
  [詳細](https://aws.amazon.com/blogs/security/inside-the-new-architecture-behind-aws-continuum-for-penetration-testing)

- **ICYMI: October 2026 @AWS Security \| AWS Security Blog*...

---

## 変更内容・新機能

- 新機能は、AWS Continuumのペネトレーションテストにおいて、HTTPSエンドポイントがTLS 1.3上でポスト量子鍵交換を受け入れるかを確認するチェックです。
- 受け入れないエンドポイントがある場合、ALBやNLBのリスナー、またはAmazon API Gatewayのリージョンカスタムドメイン向けに切り替えるセキュリティポリシー名を示した情報レベルの検出結果が1件追加されます。
- チェック対象は鍵交換のみであり、証明書は対象外です。
- Continuumでは米国東部（バージニア北部）と米国西部（オレゴン）で利用でき、AWS Security Agentでは利用可能な15リージョンすべてで同じチェックが含まれます。
- 本更新は、どのエンドポイントに更新が必要かを把握したいセキュリティチームに適しています。

---

## まとめ

- AWS Continuum for penetration testing now includes post\-quantum TLS checks について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-pq-tls-checks/)

### 関連情報

- [Inside the new architecture behind AWS Continuum for Penetration Testing \| AWS Security Blog](https://aws.amazon.com/blogs/security/inside-the-new-architecture-behind-aws-continuum-for-penetration-testing)
- [ICYMI: October 2026 @AWS Security \| AWS Security Blog](https://aws.amazon.com/blogs/security/icymi-october-2026-aws-security)
- [Penetration testing every deployment with AWS Continuum \| AWS Security Blog](https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum)
- [A Summary of AWS Security, Identity, and Governance Updates from re:Invent 2026](https://zenn.dev/cscloud_blog/articles/aws-update-reinvent-2026-for-security?locale=en)
- [AI Penetration Testing with AWS Continuum by Assembly \| AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-apfxgkdpl2g6i?sr=0-0&ref_=ucaf&applicationId=AWSMPContessa)