# Amazon S3 File GatewayがActive Directory向けにLDAPSをサポート

AWS Storage Gateway now supports LDAPS for Active Directory on S3 File Gateway

**カテゴリ:** What's New
**公開日:** 2026\-12\-21T13:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/storage-gateway-ldaps-s3-file-gateway/)

このページでは、AWS What's Newで発表された「AWS Storage Gateway now supports LDAPS for Active Directory on S3 File Gateway」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon S3 File GatewayがMicrosoft Active DirectoryとのSMBファイル共有でLDAPSをサポートするようになりました。本更新は、ディレクトリ通信の暗号化をセキュリティ基準とする組織に適しています。

## このアップデートで何が変わったか

- 新機能は、Amazon S3 File GatewayとMicrosoft Active Directory間のSMBファイル共有向けLDAP over TLS（LDAPS）のサポートです。
- 本機能は、ゲートウェイとドメインコントローラー間のディレクトリ通信を暗号化します。
- お客様が提供する認証局で署名された証明書を持つドメインコントローラーのみが信頼され、今後のドメイン参加にLDAPSを強制できます。
- ゲートウェイは、CA証明書の有効期限の30日前にヘルス通知を送信します。
- 本更新は、セキュリティ基準としてすべてのActive Directory接続にLDAPSを必要とする組織に適しています。

## 対象ユーザー

- 新機能は、Amazon S3 File GatewayとMicrosoft Active Directory間のSMBファイル共有向けLDAP over TLS（LDAPS）のサポートです。
- 本機能は、ゲートウェイとドメインコントローラー間のディレクトリ通信を暗号化します。
- お客様が提供する認証局で署名された証明書を持つドメインコントローラーのみが信頼され、今後のドメイン参加にLDAPSを強制できます。
- ゲートウェイは、CA証明書の有効期限の30日前にヘルス通知を送信します。
- 本更新は、セキュリティ基準としてすべてのActive Directory接続にLDAPSを必要とす

## 詳細

- 新機能は、Amazon S3 File GatewayとMicrosoft Active Directory間のSMBファイル共有向けLDAP over TLS（LDAPS）のサポートです。
- 本機能は、ゲートウェイとドメインコントローラー間のディレクトリ通信を暗号化します。
- お客様が提供する認証局で署名された証明書を持つドメインコントローラーのみが信頼され、今後のドメイン参加にLDAPSを強制できます。
- ゲートウェイは、CA証明書の有効期限の30日前にヘルス通知を送信します。
- 本更新は、セキュリティ基準としてすべてのActive Directory接続にLDAPSを必要とする組織に適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/storage-gateway-ldaps-s3-file-gateway/)