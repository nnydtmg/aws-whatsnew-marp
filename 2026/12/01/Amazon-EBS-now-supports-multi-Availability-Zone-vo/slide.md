---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon EBSがマルチアベイラビリティーゾーンボリュームをサポート

Amazon EBS now supports multi-Availability Zone volumes

**What's New** | 2026-11-30T16:45:00

---

## 概要

- Amazon EBSはマルチアベイラビリティーゾーンボリュームを新たにサポートするようになりました。
- この機能はビジネスクリティカルなワークロードの耐障害性を向上させたいお客様に適しております。
- データは2つの独立したアベイラビリティーゾーンに同期的に書き込まれ、gp3およびio2では計画的なダウンタイムや予期しないイベント時にもデータが利用可能です。

---

## 前提・背景

### 関連する最近の動向

- **Amazon EBS now supports multi-Availability Zone volumes - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes)

- **Amazon EBS multi-AZ volumes user guide**
  [詳細](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-multi-az-volumes.html)

- **Amazon Elastic Block Store**
  [詳細](https://aws.amazon.com/ebs/)

---

## 変更内容・新機能

Amazon EBS now supports multi-Availability Zone volumes for increased resilience within a Region. EBS has always replicated your data within a single-Availability Zone (AZ) and now with multi-AZ volumes your data is synchronously written across two independent Availability Zones, increasing availability and durability. For gp3 and io2, your data stays available through planned application downtime and unexpected events without you having to build and manage your own cross-AZ replication. You can

---

## 効果・メリット

- Amazon EBSはマルチアベイラビリティーゾーンボリュームを新たにサポートするようになりました。
- この機能はビジネスクリティカルなワークロードの耐障害性を向上させたいお客様に適しております。
- データは2つの独立したアベイラビリティーゾーンに同期的に書き込まれ、gp3およびio2では計画的なダウンタイムや予期しないイベント時にもデータが利用可能です。

---

## まとめ

- Amazon EBS now supports multi-Availability Zone volumes について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes)

### 関連情報

- [Amazon EBS now supports multi-Availability Zone volumes - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes)
- [Amazon EBS multi-AZ volumes user guide](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-multi-az-volumes.html)
- [Amazon Elastic Block Store](https://aws.amazon.com/ebs/)