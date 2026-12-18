---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon SESがDomain Connectによる自動ドメイン検証をサポート

Amazon SES now supports automatic domain verification with Domain Connect

**What's New** | 2026\-12\-18T08:00:00

---

## 概要

- Amazon SESはDomain Connectによる自動ドメイン検証をサポートするようになりました。
- この機能はDNSレコードの手動作成を削減したいお客様に適しております。

---

## 前提・背景

### これまでの課題

-新機能は、Amazon SESがDomain Connectを使用したドメインの自動検証をサポートするようになったことです。
- Domain Connectは主要なDNSプロバイダーが採用するオープンプロトコルであり、プロバイダーがお客様に代わってDNSレコードを適用いたします。
- 以前は送信ドメインの検証にDKIM、カスタムMAIL FROM、DMARCなどのDNSレコードを手動で作成し伝播をお待ちいただく必要がございました。
- 現在はSESコンソールで検証を選択しDNSプロバイダーに

---

### 関連する最近の動向

- **Resend Domain Verification Token for Amazon SES \| MailTester**
  Resend Domain Verification Token for Amazon S...

---

## 変更内容・新機能

-新機能は、Amazon SESがDomain Connectを使用したドメインの自動検証をサポートするようになったことです。
- Domain Connectは主要なDNSプロバイダーが採用するオープンプロトコルであり、プロバイダーがお客様に代わってDNSレコードを適用いたします。
- 以前は送信ドメインの検証にDKIM、カスタムMAIL FROM、DMARCなどのDNSレコードを手動で作成し伝播をお待ちいただく必要がございました。
- 現在はSESコンソールで検証を選択しDNSプロバイダーにサインインして承認するだけでレコードが自動的に追加されます。
- この更新は送信ドメインを検証するお客様に適しており、手動手順とタイプミスによる失敗の可能性を低減いたします。

---

## 効果・メリット

- Amazon SESはDomain Connectによる自動ドメイン検証をサポートするようになりました。
- この機能はDNSレコードの手動作成を削減したいお客様に適しております。

---

## まとめ

- Amazon SES now supports automatic domain verification with Domain Connect について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-domain-connect/)

### 関連情報

- [Resend Domain Verification Token for Amazon SES \| MailTester](https://mailtester.com/blog/resend-domain-verification-token-amazon-ses)
- [VerifyDomainIdentity \(AWS\): SES Sender Domain Added \| Forestall](https://forestall.io/resources/detection-sources/aws-cloudtrail-event-verifydomainidentity)
- [Amazon SES Verification &amp; Authentication \| MailTester](https://mailtester.com/blog/amazon-ses-domain-verification-authentication-production-deliverability)
- [How to Verify Domain on AWS SES \| MailTester](https://mailtester.com/blog/how-to-verify-domain-on-aws-ses-to-eliminate-550-5-7-1-spam-score-warning)
- [One approval instead of five DNS records: Domain Connect on SMTPfast \- SMTPfast](https://smtpfa.st/blog/domain-connect-one-click-dns)