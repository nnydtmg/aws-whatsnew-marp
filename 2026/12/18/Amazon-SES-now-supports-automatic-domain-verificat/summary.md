# Amazon SESがDomain Connectによる自動ドメイン検証をサポート

Amazon SES now supports automatic domain verification with Domain Connect

**カテゴリ:** What's New
**公開日:** 2026\-12\-18T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-domain-connect/)

このページでは、AWS What's Newで発表された「Amazon SES now supports automatic domain verification with Domain Connect」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon SESはDomain Connectによる自動ドメイン検証をサポートするようになりました。この機能はDNSレコードの手動作成を削減したいお客様に適しております。

## このアップデートで何が変わったか

-新機能は、Amazon SESがDomain Connectを使用したドメインの自動検証をサポートするようになったことです。
- Domain Connectは主要なDNSプロバイダーが採用するオープンプロトコルであり、プロバイダーがお客様に代わってDNSレコードを適用いたします。
- 以前は送信ドメインの検証にDKIM、カスタムMAIL FROM、DMARCなどのDNSレコードを手動で作成し伝播をお待ちいただく必要がございました。
- 現在はSESコンソールで検証を選択しDNSプロバイダーにサインインして承認するだけでレコードが自動的に追加されます。
- この更新は送信ドメインを検証するお客様に適しており、手動手順とタイプミスによる失敗の可能性を低減いたします。

## 詳細

-新機能は、Amazon SESがDomain Connectを使用したドメインの自動検証をサポートするようになったことです。
- Domain Connectは主要なDNSプロバイダーが採用するオープンプロトコルであり、プロバイダーがお客様に代わってDNSレコードを適用いたします。
- 以前は送信ドメインの検証にDKIM、カスタムMAIL FROM、DMARCなどのDNSレコードを手動で作成し伝播をお待ちいただく必要がございました。
- 現在はSESコンソールで検証を選択しDNSプロバイダーにサインインして承認するだけでレコードが自動的に追加されます。
- この更新は送信ドメインを検証するお客様に適しており、手動手順とタイプミスによる失敗の可能性を低減いたします。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-domain-connect/)