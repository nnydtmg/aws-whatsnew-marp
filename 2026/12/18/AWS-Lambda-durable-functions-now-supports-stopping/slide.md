---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Lambda durable functions で複数実行の一括停止が可能に

AWS Lambda durable functions now supports stopping executions in bulk

**What's New** | 2026\-12\-18T17:37:00

---

## 概要

- AWS Lambda durable functionsは、単一のAPIで複数の耐久実行を一括停止できる新機能を提供いたします。
- 本機能は、本番環境での大規模運用や障害対応を行うお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **Managing durable executions \- AWS Lambda**
  Managing durable executions Stop – End an execution permanently. Stopping an execution doesn't undo...
  [詳細](https://docs.aws.amazon.com/zh_cn/lambda/latest/dg/durable-managing-executions.html)

- **Deleting durable executions \- AWS Lambda**
  Deleting durable executions Delete an execution Deleting an execution that just finished ...

---

## 変更内容・新機能

- 新機能は、AWS Lambda durable functionsにおいて、StopDurableExecutionsByFunction APIを用いて複数の耐久実行を一括で停止できることです。
- 関数バージョンや開始時刻を指定でき、ドライランでの事前確認およびジョブの追跡・キャンセルも可能です。
- 本アップデートは、本番環境で大規模に運用するお客様や、障害や不正なデプロイ後に多数の実行を停止する必要がある運用担当者に適しています。

---

## まとめ

- AWS Lambda durable functions now supports stopping executions in bulk について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/)

### 関連情報

- [Managing durable executions \- AWS Lambda](https://docs.aws.amazon.com/zh_cn/lambda/latest/dg/durable-managing-executions.html)
- [Deleting durable executions \- AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/durable-delete.html)
- [AWS Lambda durable functions now supports pausing and deleting executions \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/lambda-durable-pause-delete)
- [Set up AWS Lambda Durable Functions through the AWS Console \| AWS Builder Center](https://builder.aws.com/content/3JzcMGV7ndEQgOVvVALY5wUZhzx/set-up-aws-lambda-durable-functions-through-the-aws-console)
- [Lambda durable functions quotas: what changes for agents](https://www.korvaed.com/blog/lambda-durable-functions-quotas-ai-agents)