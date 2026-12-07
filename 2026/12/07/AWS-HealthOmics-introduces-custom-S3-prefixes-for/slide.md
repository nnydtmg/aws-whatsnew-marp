---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS HealthOmicsがラン出力向けカスタムS3プレフィックスをサポート

AWS HealthOmics introduces custom S3 prefixes for run outputs

**What's New** | 2026-12-07T17:00:00

---

## 概要

- AWS HealthOmicsにカスタム出力プレフィックスが追加され、ラン出力を指定したAmazon S3の場所へ直接配置できるようになりました。
- 本機能は下流システムとの連携を効率化したいヘルスケアおよびライフサイエンスのお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **Document history for the HealthOmics User Guide - AWS HealthOmics**
  [詳細](https://docs.aws.amazon.com/omics/latest/dev/doc-history.html)

- **HealthOmics run outputs - AWS HealthOmics**
  [詳細](https://docs.aws.amazon.com/omics/latest/dev/workflows-run-outputs.html)

- **Start a run in HealthOmics - AWS HealthOmics**
  [詳細](https://docs.aws.amazon.com/omics/latest/dev/starting-a...

---

## 変更内容・新機能

-新機能は、AWS HealthOmicsのラン出力向けカスタムS3プレフィックスです。
-お客様はAmazon S3上の出力配置先を制御し、デフォルトのプレフィックスを省略できます。
-ラン完了後のファイル移動なしで、パイプラインや分析ツールが期待する場所へ出力できます。
-本アップデートは、下流システムとの統合を簡素化したいヘルスケアおよびライフサイエンスのお客様に適しています。

---

## まとめ

- AWS HealthOmics introduces custom S3 prefixes for run outputs について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-custom-output-prefixes/)

### 関連情報

- [Document history for the HealthOmics User Guide - AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/doc-history.html)
- [HealthOmics run outputs - AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/workflows-run-outputs.html)
- [Start a run in HealthOmics - AWS HealthOmics](https://docs.aws.amazon.com/omics/latest/dev/starting-a-run.html)