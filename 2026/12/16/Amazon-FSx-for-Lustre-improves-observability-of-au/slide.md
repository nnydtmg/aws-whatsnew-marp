---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon FSx for Lustre が自動エクスポート/インポート向け CloudWatch メトリクスを追加

Amazon FSx for Lustre improves observability of automatic export and import with new Amazon CloudWatch metrics

**What's New** | 2026-12-15T08:00:00

---

## 概要

- Amazon FSx for Lustreは、自動エクスポートおよびインポート向けの新たなCloudWatchメトリクスを追加し、操作の成功と失敗を可視化できるようになりました。
- 本機能は追加料金なしでご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **Amazon FSx for Lustre metrics and dimensions - FSx for Lustre**
  [詳細](https://docs.aws.amazon.com/fsx/latest/LustreGuide/fs-metrics.html)

- **Automatically export updates to your S3 bucket - FSx for Lustre**
  [詳細](https://docs.aws.amazon.com/fsx/latest/LustreGuide/autoexport-data-repo-dra.html)

- **Automatically import updates from your S3 bucket - FSx for Lustre**
  [詳細](ht...

---

## 変更内容・新機能

Amazon FSx for Lustreがデータリポジトリ関連付け（DRA）における自動エクスポートおよびインポート向けに、成功および失敗した操作数を可視化する4つの追加のAmazon CloudWatchメトリクスを提供します。CompletedOperationsとFailedOperationsメトリクスを既存のAgeOfOldestQueuedMessageおよびRepositoryRenameOperationsメトリクスと並用することで、自動エクスポート/インポートの可観測性が向上します。例えばAgeOfOldestQueuedMessageが上昇している場合、CompletedOperationsでエクスポートが進行中かを確認できます。FailedOperationsでエラー発生率を監視し、CloudWatchアラームで通知を設定できます。自動エクスポートまたはインポートが有効なすべてのFSx for Lustreファイルシステムで追加料金なしで利用可能です（中国リージョンを除く）。

---

## 効果・メリット

- Amazon FSx for Lustreがデータリポジトリ関連付け（DRA）における自動エクスポートおよびインポート向けに、成功および失敗した操作数を可視化する4つの追加のAmazon CloudWatchメトリクスを提供します。
- CompletedOperationsとFailedOperationsメトリクスを既存のAgeOfOldestQueuedMessageおよびRepositoryRenameOperationsメトリクスと並用することで、自動エクスポート/インポートの可観測性が向上します。
- 例えばAgeOfOldestQueuedMessageが上昇している場合、CompletedOperationsでエクスポートが進行中かを確認できます。
- FailedOperationsでエラー発生率を監視し、CloudWatchアラームで通知を設定できます。
- 自動エ

---

## ユースケース

Amazon FSx for Lustreがデータリポジトリ関連付け（DRA）における自動エクスポートおよびインポート向けに、成功および失敗した操作数を可視化する4つの追加のAmazon CloudWatchメトリクスを提供します。CompletedOperationsとFailedOperationsメトリクスを既存のAgeOfOldestQueuedMessageおよびRepositoryRenameOperationsメトリクスと並用することで、自動エクスポート/インポートの可観測性が向上します。例えばAgeOfOldestQueuedMessageが上昇している場合、Completed

---

## まとめ

- Amazon FSx for Lustre improves observability of automatic export and import with new Amazon CloudWatch metrics について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-fsx-lustre-cloudwatch-metrics/)

### 関連情報

- [Amazon FSx for Lustre metrics and dimensions - FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/fs-metrics.html)
- [Automatically export updates to your S3 bucket - FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/autoexport-data-repo-dra.html)
- [Automatically import updates from your S3 bucket - FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/autoimport-data-repo-dra.html)