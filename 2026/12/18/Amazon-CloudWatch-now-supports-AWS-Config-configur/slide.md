---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon CloudWatchがAWS Config構成アイテムの取り込みをサポート

Amazon CloudWatch now supports AWS Config configuration items

**What's New** | 2026\-12\-17T18:00:00

---

## 概要

- Amazon CloudWatchがAWS Configの構成アイテム取り込みに対応し、構成変更を運用テレメトリと合わせて分析できるようになりました。
- セキュリティ、コンプライアンス、運用チームおよび中央セキュリティチームに適したアップデートです。

---

## 前提・背景

### 関連する最近の動向

- **Amazon CloudWatch Omni のご紹介：アプリケーション向けのコラボレーション型 AI を活用したオブザーバビリティ**
  CloudWatch Omni はインフラストラクチャのコンポーネント単位ではなく、アプリケーション単位でテレメトリーデータを整理します。このシステムは、テレメトリーデータと AWS Config の...
  [詳細](https://aws.amazon.com/jp/blogs/news/introducing-amazon-cloudwatch-omni-collaborative-ai-powered-observability-for-your-applications)

- **Now on Amazon CloudWatch Omni: collaborative AI\-powered obs...

---

## 変更内容・新機能

-新機能は、Amazon CloudWatchによるAWS Config構成アイテム（CI）の取り込み対応です。
- リソース構成の変更を、運用テレメトリと合わせてCloudWatchおよびCloudWatch Omniで分析できます。
- CIは記録後にCloudWatch Logsへ配信され、Omni、Logs Insights、アラームで利用できます。
- 本アップデートは、セキュリティ、コンプライアンス、運用チームに適しております。
- 中央セキュリティチームによる組織横断の収集と集約にも有用です。

---

## まとめ

- Amazon CloudWatch now supports AWS Config configuration items について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-aws-config-items/)

### 関連情報

- [Amazon CloudWatch Omni のご紹介：アプリケーション向けのコラボレーション型 AI を活用したオブザーバビリティ](https://aws.amazon.com/jp/blogs/news/introducing-amazon-cloudwatch-omni-collaborative-ai-powered-observability-for-your-applications)
- [Now on Amazon CloudWatch Omni: collaborative AI\-powered observability for your applications](https://aws.amazon.com/blogs/aws/introducing-amazon-cloudwatch-omni-collaborative-ai-powered-observability-for-your-applications)
- [AWS CloudTrail と CloudWatch・AWS Config の違いと使い分け（2026年版）](https://tomodahinata.com/blog/aws-cloudtrail-vs-cloudwatch-config-difference-when-to-use-guide)
- [AWS Config now supports 77 new resource types](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-config-new-resource-types)
- [What AWS Config actually costs \(2026\)](https://akalcloud.ai/blog/aws-config-cost)