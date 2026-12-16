# Amazon FSx for Lustre が自動エクスポート/インポート向け CloudWatch メトリクスを追加

Amazon FSx for Lustre improves observability of automatic export and import with new Amazon CloudWatch metrics

**カテゴリ:** What's New
**公開日:** 2026-12-15T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-fsx-lustre-cloudwatch-metrics/)

このページでは、AWS What's Newで発表された「Amazon FSx for Lustre improves observability of automatic export and import with new Amazon CloudWatch metrics」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon FSx for Lustreは、自動エクスポートおよびインポート向けの新たなCloudWatchメトリクスを追加し、操作の成功と失敗を可視化できるようになりました。本機能は追加料金なしでご利用いただけます。

## このアップデートで何が変わったか

Amazon FSx for Lustreがデータリポジトリ関連付け（DRA）における自動エクスポートおよびインポート向けに、成功および失敗した操作数を可視化する4つの追加のAmazon CloudWatchメトリクスを提供します。CompletedOperationsとFailedOperationsメトリクスを既存のAgeOfOldestQueuedMessageおよびRepositoryRenameOperationsメトリクスと並用することで、自動エクスポート/インポートの可観測性が向上します。例えばAgeOfOldestQueuedMessageが上昇している場合、CompletedOperationsでエクスポートが進行中かを確認できます。FailedOperationsでエラー発生率を監視し、CloudWatchアラームで通知を設定できます。自動エクスポートまたはインポートが有効なすべてのFSx for Lustreファイルシステムで追加料金なしで利用可能です（中国リージョンを除く）。

## 対象ユーザー

Amazon FSx for Lustreがデータリポジトリ関連付け（DRA）における自動エクスポートおよびインポート向けに、成功および失敗した操作数を可視化する4つの追加のAmazon CloudWatchメトリクスを提供します。CompletedOperationsとFailedOperationsメトリクスを既存のAgeOfOldestQueuedMessageおよびRepositoryRenameOperationsメトリクスと並用することで、自動エクスポート/インポートの可観測性が向上します。例えばAgeOfOldestQueuedMessageが上昇している場合、Completed

## 活用シーン

Amazon FSx for Lustreがデータリポジトリ関連付け（DRA）における自動エクスポートおよびインポート向けに、成功および失敗した操作数を可視化する4つの追加のAmazon CloudWatchメトリクスを提供します。CompletedOperationsとFailedOperationsメトリクスを既存のAgeOfOldestQueuedMessageおよびRepositoryRenameOperationsメトリクスと並用することで、自動エクスポート/インポートの可観測性が向上します。例えばAgeOfOldestQueuedMessageが上昇している場合、Completed

## 詳細

Amazon FSx for Lustreがデータリポジトリ関連付け（DRA）における自動エクスポートおよびインポート向けに、成功および失敗した操作数を可視化する4つの追加のAmazon CloudWatchメトリクスを提供します。CompletedOperationsとFailedOperationsメトリクスを既存のAgeOfOldestQueuedMessageおよびRepositoryRenameOperationsメトリクスと並用することで、自動エクスポート/インポートの可観測性が向上します。例えばAgeOfOldestQueuedMessageが上昇している場合、CompletedOperationsでエクスポートが進行中かを確認できます。FailedOperationsでエラー発生率を監視し、CloudWatchアラームで通知を設定できます。自動エクスポートまたはインポートが有効なすべてのFSx for Lustreファイルシステムで追加料金なしで利用可能です（中国リージョンを除く）。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-fsx-lustre-cloudwatch-metrics/)