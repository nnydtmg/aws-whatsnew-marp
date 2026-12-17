---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Aurora PostgreSQLでデータベースクラスターグループがプレビュー提供開始

Announcing database cluster groups for Amazon Aurora PostgreSQL \(Preview\)

**What's New** | 2026\-12\-17T17:00:00

---

## 概要

- AWSはAmazon Aurora PostgreSQL向けのデータベースクラスターグループのプレビューを発表いたしました。
- この機能は複数のクラスターをグループとして管理し、運用の簡素化と柔軟なスケーリングを実現します。

---

## 前提・背景

### 関連する最近の動向

- **AWS adds agent\-focused branching and Iceberg replication to Aurora**
  At re:Invent on December 2, 2026, AWS announced four preview features for Amazon Aurora: database br...
  [詳細](https://letsdatascience.com/news/aws-adds-agent-focused-branching-and-iceberg-replication-to-b989160f)

- **AWS adds Aurora database branches for AI agents in four\-feature preview \| Superpower Dai...

---

## 変更内容・新機能

- Amazon Aurora PostgreSQL向けのデータベースクラスターグループのプレビューが発表されました。
- 複数のデータベースクラスターをグループとして管理し、運用とスケーリングを簡素化する新機能です。
- ローリングマイナーバージョンアップグレードやメンテナンス、監視、一貫した時点へのバックアップを調整できます。
- 需要に応じてクラスターを追加または統合して容量とコストを調整できます。
- 単一のルーティングエンドポイントを持つサーバーレスルーティングレイヤーを提供します。
- スキーマベースやハッシュなどの多様なルーティングと管理されたデータ移動をサポートします。
- この更新はデータを複数のクラスターにパーティションするアプリケーションや運用を簡素化したいユーザーに適しています。

---

## まとめ

- Announcing database cluster groups for Amazon Aurora PostgreSQL \(Preview\) について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/database-cluster-groups-aurora-postgresql-preview)

### 関連情報

- [AWS adds agent\-focused branching and Iceberg replication to Aurora](https://letsdatascience.com/news/aws-adds-agent-focused-branching-and-iceberg-replication-to-b989160f)
- [AWS adds Aurora database branches for AI agents in four\-feature preview \| Superpower Daily](https://superpowerdaily.com/posts/aws-adds-aurora-database-branches-for-ai-agents-in-four-feature-preview)
- [AWS re:Invent 2026 – Day 3 Recap: Making Data and Databases Ready for AI Agents \| AWS Builder Center](https://builder.aws.com/content/3N0dHOP9y7r46tcS4dZzFQQwzmz/aws-reinvent-day-recap-making-data-and-databases-ready-for-ai-agents)
- [Aurora PostgreSQL database branching preview: limits, pricing and what else AWS announced](https://audiotale.net/articles/aurora-postgresql-database-branching-preview-limits-pricing-and-what-else-aws-an)
- [I Tried Out Data Groups \(Preview\) in Amazon Aurora PostgreSQL \| DevelopersIO](https://dev.classmethod.jp/en/articles/amazon-aurora-data-groups-preview)