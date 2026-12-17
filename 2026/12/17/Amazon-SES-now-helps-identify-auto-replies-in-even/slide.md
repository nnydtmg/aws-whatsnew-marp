---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon SESがイベント通知で自動返信を識別するAutoReplyを追加

Amazon SES now helps identify auto\-replies in event notifications

**What's New** | 2026\-12\-17T08:00:00

---

## 概要

- Amazon SESは自動返信を識別する新しいバウンスサブタイプAutoReplyを導入いたしました。
- 本機能は到達状況の把握と配信失敗への集中を望む利用者に有益です。

---

## 前提・背景

### これまでの課題

- 新機能は、Amazon SESがイベント通知において自動返信を識別する新しいバウンスサブタイプAutoReplyを提供することです。
- 本サブタイプはTransientバウンスタイプの下で報告され、Amazon SNSバウンス通知およびイベント発行先に自動的に含まれます。
- この更新は、自動返信と一時的な配信問題を区別し、実際の配信失敗に集中したい利用者に適しています。

---

### 関連する最近の動向

- **Reading Amazon SES event JSON: a field guide · EmailFig**
  Reading Amazon SES event JSON: a field guide Bounce: bounceType and bounceSubType decide what happen...
  [詳細](...

---

## 変更内容・新機能

- 新機能は、Amazon SESがイベント通知において自動返信を識別する新しいバウンスサブタイプAutoReplyを提供することです。
- 本サブタイプはTransientバウンスタイプの下で報告され、Amazon SNSバウンス通知およびイベント発行先に自動的に含まれます。
- この更新は、自動返信と一時的な配信問題を区別し、実際の配信失敗に集中したい利用者に適しています。

---

## まとめ

- Amazon SES now helps identify auto\-replies in event notifications について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-adds-autoreply-event/)

### 関連情報

- [Reading Amazon SES event JSON: a field guide · EmailFig](https://emailfig.com/blog/reading-amazon-ses-event-json)
- [How to Read an Amazon SES Bounce Notification \| AgeeBgee Solutions](https://ageebgeesolutions.com/blog/how-to-read-an-amazon-ses-bounce-notification)
- [AWS SES Auto\-Replies and Soft Bounces \| SendOps Blog](https://sendops.dev/blog/aws-ses-auto-reply-soft-bounce)
- [Amazon SES Event Destinations: The Complete Guide](https://www.sesmonitor.com/articles/amazon-ses-event-destinations-the-complete-guide)
- [Amazon SES 現在會協助識別事件通知中的自動化「開啟」和「按一下」事件 \- AWS](https://aws.amazon.com/tw/about-aws/whats-new/2026/08/amazon-ses-automated-email-interactions)