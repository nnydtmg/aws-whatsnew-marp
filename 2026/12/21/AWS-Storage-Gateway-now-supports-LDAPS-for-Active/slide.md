---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon S3 File GatewayがActive Directory向けにLDAPSをサポート

AWS Storage Gateway now supports LDAPS for Active Directory on S3 File Gateway

**What's New** | 2026\-12\-21T13:00:00

---

## 概要

- Amazon S3 File GatewayがMicrosoft Active DirectoryとのSMBファイル共有でLDAPSをサポートするようになりました。
- 本更新は、ディレクトリ通信の暗号化をセキュリティ基準とする組織に適しています。

---

## 前提・背景

### 関連する最近の動向

- **Five permissions: what a Storage Gateway domain join writes to AD \| AWS Builder Center**
  Five permissions: what a Storage Gateway domain join writes to AD To serve SMB shares with Active Di...
  [詳細](https://builder.aws.com/content/3AUM8RwXEpvolpoJFJWtNkLfW9j/five-permissions-what-a-storage-gateway-domain-join-writes-to-ad)

- **AWS Storage Gateway, in depth: file, volume and...

---

## 変更内容・新機能

- 新機能は、Amazon S3 File GatewayとMicrosoft Active Directory間のSMBファイル共有向けLDAP over TLS（LDAPS）のサポートです。
- 本機能は、ゲートウェイとドメインコントローラー間のディレクトリ通信を暗号化します。
- お客様が提供する認証局で署名された証明書を持つドメインコントローラーのみが信頼され、今後のドメイン参加にLDAPSを強制できます。
- ゲートウェイは、CA証明書の有効期限の30日前にヘルス通知を送信します。
- 本更新は、セキュリティ基準としてすべてのActive Directory接続にLDAPSを必要とする組織に適しています。

---

## まとめ

- AWS Storage Gateway now supports LDAPS for Active Directory on S3 File Gateway について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/storage-gateway-ldaps-s3-file-gateway/)

### 関連情報

- [Five permissions: what a Storage Gateway domain join writes to AD \| AWS Builder Center](https://builder.aws.com/content/3AUM8RwXEpvolpoJFJWtNkLfW9j/five-permissions-what-a-storage-gateway-domain-join-writes-to-ad)
- [AWS Storage Gateway, in depth: file, volume and tape gateways, cache and upload mechanics, sizing and failure modes](https://aicassindra.com/blogs/aws/aws_storage_gateway.html)
- [Azure Files vs AWS S3: 3 Checks for Moving Shared Drives](https://www.netsysgroup.com/blog/amazon-s3-vs-azure-files-for-business)
- [AWS Storage Gateway: Connecting On\-Premises Storage with the AWS Cloud \| AWS Builder Center](https://builder.aws.com/content/3MOkhq7Ue6DgPHjT7EdIUqcgFTZ/aws-storage-gateway-connecting-on-premises-storage-with-the-aws-cloud)
- [AWS Storage Gateway Explained: Connect On\-Premises Applications to AWS Cloud Storage \| AWS Builder Center](https://builder.aws.com/content/3LQ3Jz5y9e0s7WlSSHveaTIQky9/aws-storage-gateway-explained-connect-on-premises-applications-to-aws-cloud-storage)