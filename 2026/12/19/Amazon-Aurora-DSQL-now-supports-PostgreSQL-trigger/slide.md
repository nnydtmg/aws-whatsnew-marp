---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Aurora DSQL が PostgreSQL トリガーをサポート

Amazon Aurora DSQL now supports PostgreSQL triggers

**What's New** | 2026\-12\-18T19:23:00

---

## 概要

- Amazon Aurora DSQLがPostgreSQLトリガーをサポートし、追加料金なしですべての対応リージョンでご利用いただけます。
- テーブルやビューの変更時に関数を自動実行したいお客様に有用でございます。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Aurora DSQL now supports PL/pgSQL functions and procedures \- AWS**
  Amazon Aurora DSQL now supports PL/pgSQL, enabling developers to create and execute stored functions...
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-dsql-plpgsql-support)

- **Aurora DSQL November 2026: cross\-continent clusters, PL/pgSQL, faster writes \- DEV Community**
  TL;DR Aur...

---

## 変更内容・新機能

- 新機能は、Amazon Aurora DSQLにおけるPostgreSQLトリガーのサポートでございます。
- トリガーは、INSERT、UPDATE、DELETEによりテーブルやビューが変更された際に関数を自動実行いたします。
- 操作の前後実行、行単位またはステートメント単位、ビュー向けINSTEAD OFトリガーに対応しております。
- WHEN条件、UPDATE OF列リスト、トランジションテーブル、遅延可能な制約トリガーをPL/pgSQLで記述いただけます。
- 本機能はAurora DSQLが利用可能なすべてのAWSリージョンで追加料金なしでご利用いただけます。
- 本アップデートは、変更時の自動処理や監査記録を行いたいAurora DSQLご利用のお客様に適しております。

---

## まとめ

- Amazon Aurora DSQL now supports PostgreSQL triggers について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-triggers/)

### 関連情報

- [Amazon Aurora DSQL now supports PL/pgSQL functions and procedures \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-dsql-plpgsql-support)
- [Aurora DSQL November 2026: cross\-continent clusters, PL/pgSQL, faster writes \- DEV Community](https://dev.to/damogallagher/aurora-dsql-november-2026-cross-continent-clusters-plpgsql-faster-writes-j5m)
- [Aurora DSQL – Serverless Distributed SQL Database](https://jayendrapatil.com/amazon-aurora-dsql)
- [Using Aurora DSQL with Bref](https://bref.sh/docs/environment/database-dsql)
- [Amazon Aurora DSQL PostgreSQL Compatibility Explained](https://blogs.businesscompassllc.com/2026/11/amazon-aurora-dsql-postgresql.html)