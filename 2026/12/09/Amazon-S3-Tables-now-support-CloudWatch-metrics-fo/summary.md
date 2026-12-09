# Amazon S3 Tables がテーブルレプリケーション向け CloudWatch メトリクスをサポート

Amazon S3 Tables now support CloudWatch metrics for table replication

**カテゴリ:** What's New
**公開日:** 2026-12-08T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/s3-tables-cloudwatch-metrics/)

このページでは、AWS What's Newで発表された「Amazon S3 Tables now support CloudWatch metrics for table replication」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon S3 Tablesはテーブルレプリケーション向けCloudWatchメトリクスに対応し、レプリカの最新性や遅延を1分ごとに監視できるようになりました。単一テーブルから名前空間・テーブルバケット単位までの表示とアラーム設定が可能です。

## このアップデートで何が変わったか

Amazon S3 Tablesがテーブルレプリケーション向けのAmazon CloudWatchメトリクスをサポートしました。各レプリカテーブルの最新状態を1分ごとに追跡できます。レプリケーションレイテンシー、レプリケーション待ちの更新、および更新の成功可否を把握できます。単一テーブル、または名前空間やテーブルバケット単位でメトリクスを表示できます。CloudWatchアラームにより、しきい値超過時に通知を受け取れます。メトリクスはS3 Tablesレプリケーションが利用可能なすべてのAWSリージョンで利用できます。Amazon S3コンソール、AWS SDKs、S3 Tables API、またはAWS CLIを使って各レプリケーション宛先に対して有効化でき、標準のCloudWatch料金が適用されます。

## 対象ユーザー

Amazon S3 Tablesがテーブルレプリケーション向けのAmazon CloudWatchメトリクスをサポートしました。各レプリカテーブルの最新状態を1分ごとに追跡できます。レプリケーションレイテンシー、レプリケーション待ちの更新、および更新の成功可否を把握できます。単一テーブル、または名前空間やテーブルバケット単位でメトリクスを表示できます。CloudWatchアラームにより、しきい値超過時に通知を受け取れます。メトリクスはS3 Tablesレプリケーションが利用可能なすべてのAWSリージョンで利用できます。Amazon S3コンソール、AWS SDKs、S3 Tables API、

## 詳細

Amazon S3 Tablesがテーブルレプリケーション向けのAmazon CloudWatchメトリクスをサポートしました。各レプリカテーブルの最新状態を1分ごとに追跡できます。レプリケーションレイテンシー、レプリケーション待ちの更新、および更新の成功可否を把握できます。単一テーブル、または名前空間やテーブルバケット単位でメトリクスを表示できます。CloudWatchアラームにより、しきい値超過時に通知を受け取れます。メトリクスはS3 Tablesレプリケーションが利用可能なすべてのAWSリージョンで利用できます。Amazon S3コンソール、AWS SDKs、S3 Tables API、またはAWS CLIを使って各レプリケーション宛先に対して有効化でき、標準のCloudWatch料金が適用されます。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/s3-tables-cloudwatch-metrics/)