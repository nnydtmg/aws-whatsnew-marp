---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon S3がIntelligent-Tieringをデフォルトストレージクラスに設定可能に

Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class

**What's New** | 2026-11-29T17:00:00

---

## 概要

- Amazon S3の汎用バケットでS3 Intelligent-Tieringをデフォルトのストレージクラスとして設定できる機能が追加されました。
- 本機能は、コード変更なしにストレージコストを削減したいお客様に適しております。

---

## 前提・背景

### これまでの課題

- 新機能は、Amazon S3の汎用バケットでS3 Intelligent-Tieringをデフォルトのストレージクラスとして設定できることです。
- ストレージクラス未指定のオブジェクトは、S3 StandardではなくS3 Intelligent-Tieringに自動的に保存されます。
- 本設定はS3コンソール、AWS CLI、またはAWS SDKで行え、明示的な指定は従来どおり動作します。
- 本機能はすべてのAWSリージョンでご利用いただけ、追加料金は発生しません。
- 本アップデー

---

### 関連する最近の動向

- **S3 Storage Classes Explained (2026): Standard, Intelligent-Tiering, IA, Glacier and Express One Zone**
  [詳細](h...

---

## 変更内容・新機能

- 新機能は、Amazon S3の汎用バケットでS3 Intelligent-Tieringをデフォルトのストレージクラスとして設定できることです。
- ストレージクラス未指定のオブジェクトは、S3 StandardではなくS3 Intelligent-Tieringに自動的に保存されます。
- 本設定はS3コンソール、AWS CLI、またはAWS SDKで行え、明示的な指定は従来どおり動作します。
- 本機能はすべてのAWSリージョンでご利用いただけ、追加料金は発生しません。
- 本アップデートは、アップロードコードやサードパーティ連携を変更せずに保存方法を一元管理したいお客様に適しております。
- 取り出し料金や運用オーバーヘッドなしでストレージコストを削減したいお客様にも適しております。

---

## 効果・メリット

- - 新機能は、Amazon S3の汎用バケットでS3 Intelligent-Tieringをデフォルトのストレージクラスとして設定できることです。
- - ストレージクラス未指定のオブジェクトは、S3 StandardではなくS3 Intelligent-Tieringに自動的に保存されます。
- - 本設定はS3コンソール、AWS CLI、またはAWS SDKで行え、明示的な指定は従来どおり動作します。

---

## まとめ

- Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class/)

### 関連情報

- [S3 Storage Classes Explained (2026): Standard, Intelligent-Tiering, IA, Glacier and Express One Zone](https://encore.dev/articles/s3-storage-classes)
- [Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class)
- [Amazon S3 Intelligent-Tiering Storage Class | AWS](https://aws.amazon.com/s3/storage-classes/intelligent-tiering)
- [Using AWS S3 Intelligent-Tiering For Storage](https://kb.ctera.com/docs/using-aws-s3-intelligent-tiering-for-storage-2)
- [AWS S3 Intelligent Tiering & Savings Guide](https://pump.co/blog/amazon-s3-intelligent-tiering)