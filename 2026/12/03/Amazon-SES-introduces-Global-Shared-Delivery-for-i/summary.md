# Amazon SESがGlobal Shared Deliveryを発表、リージョン横断で配信性が向上

Amazon SES introduces Global Shared Delivery for improved deliverability across AWS Regions

**カテゴリ:** What's New
**公開日:** 2026-12-02T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-global-shared-delivery/)

このページでは、AWS What's Newで発表された「Amazon SES introduces Global Shared Delivery for improved deliverability across AWS Regions」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon SESは、リージョン横断のウォームアップ済み共有IPにより配信性を向上させるGlobal Shared Deliveryを追加費用なしで提供します。本機能は新規アカウントでデフォルト有効となり、既存のお客様はコンソールまたはAPIで有効化できます。

## このアップデートで何が変わったか

- Amazon SESが複数のAWSリージョンで運用するウォームアップ済み共有IPアドレスを活用するGlobal Shared Deliveryを発表。
- 送信元リージョンの共有IPを優先しつつ、配信性が向上する場合は他リージョンの実績あるIPを自動選択し、受信トレイ到達率を高める。
- メールの受付、処理、ログ記録は送信元リージョンで実行され、追加費用はない。
- Gmail、Yahoo、Outlookなどのメールボックスプロバイダーは送信IPのレピュテーションを受信判定に使用する。
- 2026年11月19日以降にAmazon SESの利用を開始したアカウントではデフォルト有効。
- 既存のお客様はSESコンソールのAccount dashboardまたはAPIで有効化可能。設定セット単位でも制御可能。
- Amazon SESが提供されているすべての商用AWSリージョンで利用可能。
- APIではGLOBAL（リージョン跨断）とREGIONAL（送信元リージョンのみ）を切り替え可能。

## 活用シーン

- Amazon SESが複数のAWSリージョンで運用するウォームアップ済み共有IPアドレスを活用するGlobal Shared Deliveryを発表。
- 送信元リージョンの共有IPを優先しつつ、配信性が向上する場合は他リージョンの実績あるIPを自動選択し、受信トレイ到達率を高める。
- メールの受付、処理、ログ記録は送信元リージョンで実行され、追加費用はない。
- Gmail、Yahoo、Outlookなどのメールボックスプロバイダーは送信IPのレピュテーションを受信判定に使用する。
- 2026年11月19日以降にAmazon SESの利用を開始したアカウントではデフォルト有効。
- 

## 詳細

- Amazon SESが複数のAWSリージョンで運用するウォームアップ済み共有IPアドレスを活用するGlobal Shared Deliveryを発表。
- 送信元リージョンの共有IPを優先しつつ、配信性が向上する場合は他リージョンの実績あるIPを自動選択し、受信トレイ到達率を高める。
- メールの受付、処理、ログ記録は送信元リージョンで実行され、追加費用はない。
- Gmail、Yahoo、Outlookなどのメールボックスプロバイダーは送信IPのレピュテーションを受信判定に使用する。
- 2026年11月19日以降にAmazon SESの利用を開始したアカウントではデフォルト有効。
- 既存のお客様はSESコンソールのAccount dashboardまたはAPIで有効化可能。設定セット単位でも制御可能。
- Amazon SESが提供されているすべての商用AWSリージョンで利用可能。
- APIではGLOBAL（リージョン跨断）とREGIONAL（送信元リージョンのみ）を切り替え可能。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-global-shared-delivery/)