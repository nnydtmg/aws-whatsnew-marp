---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon SQSがメッセージ属性の上限を100個へ引き上げ

Amazon SQS now supports up to 100 message attributes

**What's New** | 2026\-12\-21T08:00:00

---

## 概要

- Amazon SQSはメッセージ属性の上限を100個へ引き上げ、共有メッセージングやマルチテナント用途でのメタデータ付与を容易にします。
- 本機能は既存APIのまま、すべての商用AWSリージョンおよびAWS GovCloud（US）リージョンでご利用いただけます。

---

## 前提・背景

### これまでの課題

-新機能として、Amazon SQSはメッセージあたり最大100個のメッセージ属性をサポートするようになりました。
-従来の10個から引き上げられ、標準キューおよびFIFOキューでより豊富なメタデータを付与できるようになりました。
-生メッセージ配信を有効にしたAmazon SNSサブスクリプションからAmazon SQSキューへの配信でも、最大100個のメッセージ属性がサポートされます。
-既存のSendMessageおよびSendMessageBatch APIを用い、1 MiBの最大メッセ

---

### 関連する最近の動向

- **SNS vs SQS vs EventBridge: 4x Message Size Gap \[2026\]**
  SNS vs SQS vs EventBridge: 4x Message Size Gap SNS ...

---

## 変更内容・新機能

-新機能として、Amazon SQSはメッセージあたり最大100個のメッセージ属性をサポートするようになりました。
-従来の10個から引き上げられ、標準キューおよびFIFOキューでより豊富なメタデータを付与できるようになりました。
-生メッセージ配信を有効にしたAmazon SNSサブスクリプションからAmazon SQSキューへの配信でも、最大100個のメッセージ属性がサポートされます。
-既存のSendMessageおよびSendMessageBatch APIを用い、1 MiBの最大メッセージサイズ内でご利用いただけます。
-本更新は、共有メッセージングを運用するプラットフォームチームや、マルチテナントアプリケーションを構築するチームに適しています。

---

## まとめ

- Amazon SQS now supports up to 100 message attributes について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-sqs-100-message-attributes/)

### 関連情報

- [SNS vs SQS vs EventBridge: 4x Message Size Gap \[2026\]](https://tech-insider.org/sns-vs-sqs-vs-eventbridge-2026)
- [SQS, SNS and EventBridge Now Take 1 MiB. Your Event Still Shouldn't Carry the File \- DEV Community](https://dev.to/gabrielanhaia/sqs-sns-and-eventbridge-now-take-1-mib-your-event-still-shouldnt-carry-the-file-5d63)
- [Amazon SQSとは？FIFOと標準キューの違い・重複排除・DLQ設計【2026年10月】](https://www.issoh.co.jp/tech/details/17241)
- [SQS Message Attributes vs Message Body: Why Attributes Come Back Empty, the 10\-Attribute Limit, and the SNS Raw Delivery Rule That Drops Messages](https://www.logeshwaran.org/2026/10/sqs-message-attributes-vs-body.html)
- [Message \- Amazon Simple Queue Service](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_Message.html)