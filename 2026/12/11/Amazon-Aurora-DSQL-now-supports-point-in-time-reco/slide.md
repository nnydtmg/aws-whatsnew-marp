---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Aurora DSQL がポイントインタイムリカバリをサポート

Amazon Aurora DSQL now supports point-in-time recovery

**What's New** | 2026-12-10T08:00:00

---

## 概要

- Amazon Aurora DSQLにポイントインタイムリカバリが追加され、最大35日間の任意のナノ秒時点へクラスターを復元できるようになりました。
- 人為的ミスやアプリケーションエラーからのデータ復旧が必要なお客様に有益です。

---

## 前提・背景

### これまでの課題

Amazon Aurora DSQL は、最高レベルの可用性と事実上無制限のスケールを実現するサーバーレス分散SQLデータベースです。ポイントインタイムリカバリ（PITR）により、最大35日間の設定可能な保持期間内の任意のナノ秒にAurora DSQLクラスターを復元できます。PITRはサブ秒粒度の継続的バックアップを提供します。以前は定期的なスナップショットのみだったため、バックアップ間に書き込まれたデータを復旧できず、復旧カバレッジにギャップがありました。現在は、日付と時刻を指定するだけで、

---

### 関連する最近の動向

- **Amazon Aurora DSQL now supports point-in-time recovery - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-ne...

---

## 変更内容・新機能

Amazon Aurora DSQL は、最高レベルの可用性と事実上無制限のスケールを実現するサーバーレス分散SQLデータベースです。ポイントインタイムリカバリ（PITR）により、最大35日間の設定可能な保持期間内の任意のナノ秒にAurora DSQLクラスターを復元できます。PITRはサブ秒粒度の継続的バックアップを提供します。以前は定期的なスナップショットのみだったため、バックアップ間に書き込まれたデータを復旧できず、復旧カバレッジにギャップがありました。現在は、日付と時刻を指定するだけで、人為的ミスやアプリケーションエラーによる不要なデータ変更から復旧でき、Aurora DSQLはその正確な時点のデータで新しいクラスターを作成します。お客様はAurora DSQLコンソール、AWS CLI、またはAWS SDKを使用して1〜35日の保持期間を設定できます。PITRはAurora DSQLが利用可能なすべてのAWSリージョンで利用可能です。料金は、平均クラスターサイズに基づくストレージ料金に加え、設定した保持期間内に保持されるジャーナル書き込み、およびリストア操作に対して発生します

---

## まとめ

- Amazon Aurora DSQL now supports point-in-time recovery について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/)

### 関連情報

- [Amazon Aurora DSQL now supports point-in-time recovery - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery)
- [Protect Aurora DSQL clusters with point-in-time recovery](https://aws.amazon.com/blogs/database/protect-aurora-dsql-clusters-with-point-in-time-recovery)
- [Point-in-time recovery - Aurora DSQL User Guide](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/point-in-time-recovery.html)