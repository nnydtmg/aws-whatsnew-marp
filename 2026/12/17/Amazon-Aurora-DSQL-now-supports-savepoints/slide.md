---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Aurora DSQL がセーブポイントをサポート

Amazon Aurora DSQL now supports savepoints

**What's New** | 2026\-12\-16T21:55:00

---

## 概要

- Amazon Aurora DSQLはセーブポイントをサポートし、トランザクションの一部取り消しやエラー回復が可能になりました。
- 本機能は追加料金なしですべての対応AWSリージョンでご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **Aurora DSQL の現状 2026 \(Rails の場合\) \| diary.sorah**
  それもそのはず、SQL は喋れるものの、そのランタイムの手軽さを実現するために vanilla な PostgreSQL とは異なり、より DynamoDB のようなデータベースに近い挙動で提供されて...
  [詳細](https://diary.sorah.jp/2026/09/03/dsql-in-action)

- **Amazon Aurora DSQL previews PostgreSQL 18 version with…**
  Amazon Aurora DSQL previews PostgreSQL 18 version with always\-online upgrades Amazon Aurora DSQL ope...

---

## 変更内容・新機能

- 新機能は、Amazon Aurora DSQLがPostgreSQLのSAVEPOINT、RELEASE SAVEPOINT、およびROLLBACK TO SAVEPOINTコマンドをサポートすることです。
- セーブポイントにより、トランザクションの一部を取り消したり、エラーから回復したりしても、トランザクション全体を再開する必要がありません。
- 本アップデートは、トランザクションの部分的な取り消しやエラー回復を行いたいAurora DSQLのご利用者に適しております。
- 本機能はAurora DSQLが利用可能なすべてのAWSリージョンで、追加料金なしでご利用いただけます。

---

## まとめ

- Amazon Aurora DSQL now supports savepoints について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/)

### 関連情報

- [Aurora DSQL の現状 2026 \(Rails の場合\) \| diary.sorah](https://diary.sorah.jp/2026/09/03/dsql-in-action)
- [Amazon Aurora DSQL previews PostgreSQL 18 version with…](https://letsdatascience.com/news/amazon-aurora-dsql-previews-postgresql-18-version-with-alway-19e64ce0)
- [Aurora DSQL November 2026: cross\-continent clusters, PL/pgSQL, faster writes \- DEV Community](https://dev.to/damogallagher/aurora-dsql-november-2026-cross-continent-clusters-plpgsql-faster-writes-j5m)
- [Aurora DSQL previews always\-online major version upgrades to MVR 2026.1 \- DEV Community](https://dev.to/damogallagher/aurora-dsql-previews-always-online-major-version-upgrades-to-mvr-20261-49ni)
- [Amazon Aurora DSQL 預覽 PostgreSQL 18：雙版本在線升級如何降低遷移風險？](https://yololab.net/archives/aws-aurora-dsql-mvr-2026-1-postgresql-18-online-upgrade-preview-december-2026)