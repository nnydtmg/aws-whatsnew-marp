# Amazon S3がIntelligent-Tieringをデフォルトストレージクラスに設定可能に

Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class

**カテゴリ:** What's New
**公開日:** 2026-11-29T17:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class/)

このページでは、AWS What's Newで発表された「Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon S3の汎用バケットでS3 Intelligent-Tieringをデフォルトのストレージクラスとして設定できる機能が追加されました。本機能は、コード変更なしにストレージコストを削減したいお客様に適しております。

## このアップデートで何が変わったか

- 新機能は、Amazon S3の汎用バケットでS3 Intelligent-Tieringをデフォルトのストレージクラスとして設定できることです。
- ストレージクラス未指定のオブジェクトは、S3 StandardではなくS3 Intelligent-Tieringに自動的に保存されます。
- 本設定はS3コンソール、AWS CLI、またはAWS SDKで行え、明示的な指定は従来どおり動作します。
- 本機能はすべてのAWSリージョンでご利用いただけ、追加料金は発生しません。
- 本アップデートは、アップロードコードやサードパーティ連携を変更せずに保存方法を一元管理したいお客様に適しております。
- 取り出し料金や運用オーバーヘッドなしでストレージコストを削減したいお客様にも適しております。

## 詳細

- 新機能は、Amazon S3の汎用バケットでS3 Intelligent-Tieringをデフォルトのストレージクラスとして設定できることです。
- ストレージクラス未指定のオブジェクトは、S3 StandardではなくS3 Intelligent-Tieringに自動的に保存されます。
- 本設定はS3コンソール、AWS CLI、またはAWS SDKで行え、明示的な指定は従来どおり動作します。
- 本機能はすべてのAWSリージョンでご利用いただけ、追加料金は発生しません。
- 本アップデートは、アップロードコードやサードパーティ連携を変更せずに保存方法を一元管理したいお客様に適しております。
- 取り出し料金や運用オーバーヘッドなしでストレージコストを削減したいお客様にも適しております。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class/)