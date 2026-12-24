# AWS Continuumのペネトレーションテストがポスト量子TLSチェックに対応

AWS Continuum for penetration testing now includes post\-quantum TLS checks

**カテゴリ:** What's New
**公開日:** 2026\-12\-16T22:37:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-pq-tls-checks/)

このページでは、AWS What's Newで発表された「AWS Continuum for penetration testing now includes post\-quantum TLS checks」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Continuumのペネトレーションテストに、ポスト量子TLS鍵交換の対応状況を確認するチェックが追加されました。セキュリティチームは、更新が必要なHTTPSエンドポイントを情報レベルの検出結果として把握できます。

## このアップデートで何が変わったか

- 新機能は、AWS Continuumのペネトレーションテストにおいて、HTTPSエンドポイントがTLS 1.3上でポスト量子鍵交換を受け入れるかを確認するチェックです。
- 受け入れないエンドポイントがある場合、ALBやNLBのリスナー、またはAmazon API Gatewayのリージョンカスタムドメイン向けに切り替えるセキュリティポリシー名を示した情報レベルの検出結果が1件追加されます。
- チェック対象は鍵交換のみであり、証明書は対象外です。
- Continuumでは米国東部（バージニア北部）と米国西部（オレゴン）で利用でき、AWS Security Agentでは利用可能な15リージョンすべてで同じチェックが含まれます。
- 本更新は、どのエンドポイントに更新が必要かを把握したいセキュリティチームに適しています。

## 対象ユーザー

- 新機能は、AWS Continuumのペネトレーションテストにおいて、HTTPSエンドポイントがTLS 1.3上でポスト量子鍵交換を受け入れるかを確認するチェックです。
- 受け入れないエンドポイントがある場合、ALBやNLBのリスナー、またはAmazon API Gatewayのリージョンカスタムドメイン向けに切り替えるセキュリティポリシー名を示した情報レベルの検出結果が1件追加されます。
- チェック対象は鍵交換のみであり、証明書は対象外です。
- Continuumでは米国東部（バージニア北部）と米国西部（オレゴン）で利用でき、AWS Security Agentでは利用可能な15リ

## 詳細

- 新機能は、AWS Continuumのペネトレーションテストにおいて、HTTPSエンドポイントがTLS 1.3上でポスト量子鍵交換を受け入れるかを確認するチェックです。
- 受け入れないエンドポイントがある場合、ALBやNLBのリスナー、またはAmazon API Gatewayのリージョンカスタムドメイン向けに切り替えるセキュリティポリシー名を示した情報レベルの検出結果が1件追加されます。
- チェック対象は鍵交換のみであり、証明書は対象外です。
- Continuumでは米国東部（バージニア北部）と米国西部（オレゴン）で利用でき、AWS Security Agentでは利用可能な15リージョンすべてで同じチェックが含まれます。
- 本更新は、どのエンドポイントに更新が必要かを把握したいセキュリティチームに適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-pq-tls-checks/)