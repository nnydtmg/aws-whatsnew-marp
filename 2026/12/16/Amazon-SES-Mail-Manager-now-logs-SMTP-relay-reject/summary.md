# Amazon SES Mail ManagerがSMTPリレー拒否のログ記録に対応

Amazon SES Mail Manager now logs SMTP relay rejections

**カテゴリ:** What's New
**公開日:** 2026-12-15T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/ses-mail-manager-smtp-relay-logs/)

このページでは、AWS What's Newで発表された「Amazon SES Mail Manager now logs SMTP relay rejections」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon SES Mail Managerは、SMTPリレー拒否時に拒否された各受信者とSMTP応答、およびルールアクションのリソース詳細をログに記録するようになりました。本機能は、配信失敗の把握と追跡を必要とするITおよびメッセージングチームに適しています。

## このアップデートで何が変わったか

- 新機能は、Amazon SES Mail ManagerのルールセットログがSMTPリレー時に宛先メールサーバーが拒否した各受信者を特定し、各ルールアクションが使用したリソースの詳細を含めることです。
- 本アップデートは、レガシーなホスト型SMTPリレーの置き換えやサードパーティのメールボックスプロバイダーとの統合を行う組織、および配信失敗のアラートや未達通知、メッセージ追跡を行うITおよびメッセージングチームに適しています。

## 詳細

- 新機能は、Amazon SES Mail ManagerのルールセットログがSMTPリレー時に宛先メールサーバーが拒否した各受信者を特定し、各ルールアクションが使用したリソースの詳細を含めることです。
- 本アップデートは、レガシーなホスト型SMTPリレーの置き換えやサードパーティのメールボックスプロバイダーとの統合を行う組織、および配信失敗のアラートや未達通知、メッセージ追跡を行うITおよびメッセージングチームに適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/ses-mail-manager-smtp-relay-logs/)