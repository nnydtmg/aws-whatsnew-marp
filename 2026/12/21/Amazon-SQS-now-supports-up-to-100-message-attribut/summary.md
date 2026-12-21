# Amazon SQSがメッセージ属性の上限を100個へ引き上げ

Amazon SQS now supports up to 100 message attributes

**カテゴリ:** What's New
**公開日:** 2026\-12\-21T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-sqs-100-message-attributes/)

このページでは、AWS What's Newで発表された「Amazon SQS now supports up to 100 message attributes」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon SQSはメッセージ属性の上限を100個へ引き上げ、共有メッセージングやマルチテナント用途でのメタデータ付与を容易にします。本機能は既存APIのまま、すべての商用AWSリージョンおよびAWS GovCloud（US）リージョンでご利用いただけます。

## このアップデートで何が変わったか

-新機能として、Amazon SQSはメッセージあたり最大100個のメッセージ属性をサポートするようになりました。
-従来の10個から引き上げられ、標準キューおよびFIFOキューでより豊富なメタデータを付与できるようになりました。
-生メッセージ配信を有効にしたAmazon SNSサブスクリプションからAmazon SQSキューへの配信でも、最大100個のメッセージ属性がサポートされます。
-既存のSendMessageおよびSendMessageBatch APIを用い、1 MiBの最大メッセージサイズ内でご利用いただけます。
-本更新は、共有メッセージングを運用するプラットフォームチームや、マルチテナントアプリケーションを構築するチームに適しています。

## 詳細

-新機能として、Amazon SQSはメッセージあたり最大100個のメッセージ属性をサポートするようになりました。
-従来の10個から引き上げられ、標準キューおよびFIFOキューでより豊富なメタデータを付与できるようになりました。
-生メッセージ配信を有効にしたAmazon SNSサブスクリプションからAmazon SQSキューへの配信でも、最大100個のメッセージ属性がサポートされます。
-既存のSendMessageおよびSendMessageBatch APIを用い、1 MiBの最大メッセージサイズ内でご利用いただけます。
-本更新は、共有メッセージングを運用するプラットフォームチームや、マルチテナントアプリケーションを構築するチームに適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-sqs-100-message-attributes/)