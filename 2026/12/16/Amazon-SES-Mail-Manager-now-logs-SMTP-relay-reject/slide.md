---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon SES Mail ManagerがSMTPリレー拒否のログ記録に対応

Amazon SES Mail Manager now logs SMTP relay rejections

**What's New** | 2026-12-15T08:00:00

---

## 概要

- Amazon SES Mail Managerは、SMTPリレー拒否時に拒否された各受信者とSMTP応答、およびルールアクションのリソース詳細をログに記録するようになりました。
- 本機能は、配信失敗の把握と追跡を必要とするITおよびメッセージングチームに適しています。

---

## 前提・背景

### 関連する最近の動向

- **Postfix Relayhost Config for Amazon SES | MailTester**
  # Postfix Relayhost Config for Amazon SES 2026
## How Postfix relayhost works with Amazon SES
### SM...
  [詳細](https://mailtester.com/blog/postfix-relayhost-configuration-amazon-ses)

- **Isolate email reputation in Amazon SES Mail Manager with tenant management | AWS Messaging Blog**
  # Isolate email reputation in Amazon...

---

## 変更内容・新機能

- 新機能は、Amazon SES Mail ManagerのルールセットログがSMTPリレー時に宛先メールサーバーが拒否した各受信者を特定し、各ルールアクションが使用したリソースの詳細を含めることです。
- 本アップデートは、レガシーなホスト型SMTPリレーの置き換えやサードパーティのメールボックスプロバイダーとの統合を行う組織、および配信失敗のアラートや未達通知、メッセージ追跡を行うITおよびメッセージングチームに適しています。

---

## まとめ

- Amazon SES Mail Manager now logs SMTP relay rejections について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/ses-mail-manager-smtp-relay-logs/)

### 関連情報

- [Postfix Relayhost Config for Amazon SES | MailTester](https://mailtester.com/blog/postfix-relayhost-configuration-amazon-ses)
- [Isolate email reputation in Amazon SES Mail Manager with tenant management | AWS Messaging Blog](https://aws.amazon.com/blogs/messaging-and-targeting/isolate-email-reputation-in-amazon-ses-mail-manager-with-tenant-management)
- [Set Up SMTP Relay in Plesk: SendGrid, Mailgun & SES (2026) | CloudHouse](https://www.cloudhousetechnologies.com/blog/plesk-smtp-relay-setup-guide)
- [Amazon SES Mail Manager の宛先ドメインごとでSMTPリレーの転送先を振り分ける - サーバーワークスエンジニアブログ](https://blog.serverworks.co.jp/ses-mail-manager-smtp-relay-routing)
- [Build an AI email pipeline with Amazon Bedrock and SES Mail Manager | AWS Messaging Blog](https://aws.amazon.com/blogs/messaging-and-targeting/build-an-ai-email-pipeline-with-amazon-bedrock-and-ses-mail-manager)