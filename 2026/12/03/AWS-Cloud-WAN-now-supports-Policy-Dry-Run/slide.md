---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Cloud WANがPolicy Dry Runをサポート、変更影響を事前プレビュー

AWS Cloud WAN now supports Policy Dry Run

**What's New** | 2026-12-02T20:00:00

---

## 概要

- AWS Cloud WANのポリシードライラン機能により、コアネットワークポリシーの変更影響を事前にプレビューできます。
- このアップデートはコアネットワーク所有者に適しています。

---

## 前提・背景

### 関連する最近の動向

- **AWS Cloud WAN now supports Policy Dry Run - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cloud-wan-policy-dry-run)

- **AWS Cloud WAN Routing Policy: Fine-grained controls for your global network (Part 1)**
  [詳細](https://aws-news.com/article/2025-11-20-aws-cloud-wan-routing-policy-fine-grained-controls-for-your-global-network-part-1)

- **AWS Cloud WAN ad...

---

## 変更内容・新機能

- AWS Cloud WANはポリシーのドライランを新たにサポートします。
- コアネットワークポリシーの変更影響を本番適用前にプレビューできます。
- ドライランは新しいポリシーバージョンが生成するルートと現行のルートを比較します。
- 各ルートを追加、削除、変更、未変更としてマークし、重複ルートをフラグします。
- AWS Ops Agent for networkingをオンボードして影響の概要を取得できます。
- Network Agentに最新のドライランについて詳細な質問ができます。
- ドライランは読み取り専用であり、トラフィックの転送を変更せずデプロイをブロックしません。
- このアップデートはコアネットワークの所有者に適しています。
- グローバルネットワークが成長している管理者に適しています。

---

## まとめ

- AWS Cloud WAN now supports Policy Dry Run について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cloud-wan-policy-dry-run/)

### 関連情報

- [AWS Cloud WAN now supports Policy Dry Run - AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cloud-wan-policy-dry-run)
- [AWS Cloud WAN Routing Policy: Fine-grained controls for your global network (Part 1)](https://aws-news.com/article/2025-11-20-aws-cloud-wan-routing-policy-fine-grained-controls-for-your-global-network-part-1)
- [AWS Cloud WAN adds Routing Policy for advanced traffic control](https://westloop.io/post/aws-cloud-wan-adds-routing-policy-for-advanced-traffic-control-and-flexible-network-deployments)