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

- Amazon Aurora DSQLにポイントインタイムリカバリ（PITR）が追加され、最大35日間の任意のナノ秒時点へクラスターを復元できるようになりました。
- 継続的バックアップによりサブ秒粒度で復旧可能で、人為的ミスやアプリケーションエラーからのデータ復旧が必要なお客様に有益です。

---

## 前提・背景

### これまでの課題

Amazon Aurora DSQL は、最高レベルの可用性と実質無制限のスケールを目的に構築されたサーバーレスの分散SQLデータベースです。ポイントインタイムリカバリ（PITR）により、最大35日間の設定可能な保持期間内の任意のナノ秒時点へAurora DSQLクラスターを復元できます。PITRはサブ秒粒度の継続的バックアップを提供します。これまでは定期スナップショットのため、バックアップ間に書き込まれたデータは復旧できず、復旧カバレッジに欠落がありました。今回、日時を指定するだけでAuror

---

### 関連する最近の動向

- **Protect Amazon Aurora DSQL clusters using AWS Backup | AWS Storage Blog**
  [詳細](https://aws.amazon.com/blogs/s...

---

## 変更内容・新機能

Amazon Aurora DSQL は、最高レベルの可用性と実質無制限のスケールを目的に構築されたサーバーレスの分散SQLデータベースです。ポイントインタイムリカバリ（PITR）により、最大35日間の設定可能な保持期間内の任意のナノ秒時点へAurora DSQLクラスターを復元できます。PITRはサブ秒粒度の継続的バックアップを提供します。これまでは定期スナップショットのため、バックアップ間に書き込まれたデータは復旧できず、復旧カバレッジに欠落がありました。今回、日時を指定するだけでAurora DSQLがその瞬間のデータを持つ新規クラスターを作成し、人為的ミスやアプリケーションエラーによる不要なデータ変更から復旧できます。保持期間はAurora DSQLコンソール、AWS CLI、AWS SDKで１〜35日に設定可能です。PITRはAurora DSQLが利用可能なすべてのAWSリージョンで利用できます。課金は平均クラスターサイズと保持期間内のジャーナル書き込みに基づくストレージ料金、およびリストア操作料金が発生します。

---

## まとめ

- Amazon Aurora DSQL now supports point-in-time recovery について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/)

### 関連情報

- [Protect Amazon Aurora DSQL clusters using AWS Backup | AWS Storage Blog](https://aws.amazon.com/blogs/storage/protect-amazon-aurora-dsql-clusters-using-aws-backup)
- [Amazon Aurora DSQL restore - AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-auroradsql.html)
- [AWS Backup improves Aurora DSQL multi-Region restore workflow - AWS](https://aws.amazon.com/about-aws/whats-new/2025/07/aws-backup-aurora-dsql-multi-region-restore-workflow)
- [Streamlining Point-in-Time Recovery (PITR) for Amazon Aurora with AWS Backup](https://aws.amazon.com/blogs/storage/streamlining-point-in-time-recovery-pitr-for-amazon-aurora-with-aws-backup)