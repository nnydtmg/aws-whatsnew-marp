---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Connect Customer Profiles が Global Resiliency をサポート

Amazon Connect Customer Profiles now supports Amazon Connect Customer Global Resiliency

**What's New** | 2026\-12\-21T20:00:00

---

## 概要

- Amazon Connect Customer Profilesがグローバルレジリエンシーに対応し、リンクされたリージョン間で顧客プロファイルを双方向に複製できるようになりました。
- 複数リージョンでの一貫した顧客対応と事業継続を求めるお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Connect Customer Global Resiliency now moves customer first callbacks to linked AWS Region during a region switch \- AWS**
  Amazon Connect Customer Global Resiliency now moves queued customer first callbacks to your linked A...
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/connect-customer-global-resiliency-customer-first-callback)

- **Amazon Connect Custome...

---

## 変更内容・新機能

- 新機能は、Amazon Connect Customer Profilesにおける顧客データのグローバルレジリエンシーです。
- ソースリージョンで一度設定すると、設定、算出属性定義、レイアウトがレプリカリージョンへコピーされます。
- プロファイルデータは双方向に複製され、両リージョンの担当者が同一の顧客情報を一貫して参照できます。
- 本機能は、米国東部（バージニア北部）と米国西部（オレゴン）のリンクされたリージョンでご利用いただけます。
- 本アップデートは、複数リージョンで稼働するコンタクトセンターや事業継続を重視するお客様に適しております。

---

## まとめ

- Amazon Connect Customer Profiles now supports Amazon Connect Customer Global Resiliency について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/connect-profiles-global-resiliency/)

### 関連情報

- [Amazon Connect Customer Global Resiliency now moves customer first callbacks to linked AWS Region during a region switch \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/connect-customer-global-resiliency-customer-first-callback)
- [Amazon Connect Customer new features: 2024, 2025 and 2026](https://www.digiclarity.com/blog/amazon-connect-new-features-2024-2026)
- [Update integrations \(3p apps\) across Linked AWS regions \- Amazon Connect Customer](https://docs.aws.amazon.com/connect/latest/adminguide/update-integrations-across-regions.html)
- [Amazon Connect Customer Global Resiliency now supports persistent chat across linked AWS Regions \| The AWS News Feed](https://aws-news.com/article/2026-10-23-amazon-connect-customer-global-resiliency-now-supports-persistent-chat-across-linked-aws-regions)
- [Amazon Connect Customer Global Resiliency now provides business users visibility into resiliency readiness across linked Regions \| The AWS News Feed](https://aws-news.com/article/2026-10-19-amazon-connect-customer-global-resiliency-now-provides-business-users-visibility-into-resiliency-readiness-across-linked-regions)