# AWS Lambda durable functions で複数実行の一括停止が可能に

AWS Lambda durable functions now supports stopping executions in bulk

**カテゴリ:** What's New
**公開日:** 2026\-12\-18T17:37:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/)

このページでは、AWS What's Newで発表された「AWS Lambda durable functions now supports stopping executions in bulk」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Lambda durable functionsは、単一のAPIで複数の耐久実行を一括停止できる新機能を提供いたします。本機能は、本番環境での大規模運用や障害対応を行うお客様に適しております。

## このアップデートで何が変わったか

- 新機能は、AWS Lambda durable functionsにおいて、StopDurableExecutionsByFunction APIを用いて複数の耐久実行を一括で停止できることです。
- 関数バージョンや開始時刻を指定でき、ドライランでの事前確認およびジョブの追跡・キャンセルも可能です。
- 本アップデートは、本番環境で大規模に運用するお客様や、障害や不正なデプロイ後に多数の実行を停止する必要がある運用担当者に適しています。

## 詳細

- 新機能は、AWS Lambda durable functionsにおいて、StopDurableExecutionsByFunction APIを用いて複数の耐久実行を一括で停止できることです。
- 関数バージョンや開始時刻を指定でき、ドライランでの事前確認およびジョブの追跡・キャンセルも可能です。
- 本アップデートは、本番環境で大規模に運用するお客様や、障害や不正なデプロイ後に多数の実行を停止する必要がある運用担当者に適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/)