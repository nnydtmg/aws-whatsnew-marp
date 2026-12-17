---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWSがPayment Thresholdを発表、予期しない請求の事前把握が可能に

AWS announces Payment Threshold to help customers anticipate unexpected charges

**What's New** | 2026\-12\-17T17:00:00

---

## 概要

- AWSはクレジットカードまたはデビットカード払いの対象顧客向けに支払いしきい値（Payment Threshold）を発表しました。
- これにより、使用量の急増を早期に発見し対応できるようになります。

---

## 前提・背景

### 関連する最近の動向

- **AWS Free Tier in 2026: Build, Learn, and Avoid Surprise Charges \| AWS Builder Center**
  AWS Free Tier in 2026: Build, Learn, and Avoid Surprise Charges RDS: stopping is not complete cleanu...
  [詳細](https://builder.aws.com/content/3JW3kTH5S2UOzu1rvebQ1SDin34/aws-free-tier-in-build-learn-and-avoid-surprise-charges)

- **Payment Threshold \- AWS Billing**
  Payment Threshold Pay...

---

## 変更内容・新機能

対象のお客様がAWS Billing and Cost Managementコンソールの支払いページで支払いしきい値を確認できます。支払いしきい値は、請求月にカード確認前にAWSが蓄積を許可する使用量の金額です。AWSはアカウント履歴、支払い履歴、および売り手記録に基づいてこれを設定します。使用量がしきい値に達すると、メールで通知され、支払いページにステータスが表示されます。この更新は、クレジットカードまたはデビットカードでお支払いの対象顧客に適しています。予期しない請求を事前に把握したいお客様にとって有益です。Payment Thresholdは請求月中の使用量をカードがカバーできるかを確認するための機能です。しきい値に達すると、AWSはデフォルトかバックアップカードに十分な残高があるかを確認します。これは追加課金ではなく、通常の月次請求書には影響しません。AWS Management Consoleの支払いページで使用量としきい値を追跡できます。

---

## まとめ

- AWS announces Payment Threshold to help customers anticipate unexpected charges について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-payment-threshold/)

### 関連情報

- [AWS Free Tier in 2026: Build, Learn, and Avoid Surprise Charges \| AWS Builder Center](https://builder.aws.com/content/3JW3kTH5S2UOzu1rvebQ1SDin34/aws-free-tier-in-build-learn-and-avoid-surprise-charges)
- [Payment Threshold \- AWS Billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/payment-threshold.html)
- [What Happens When You Stop Paying Your AWS Bill? \| AWS Builder Center](https://builder.aws.com/content/3Mr7uR2ChR0QCNgD2VJjjJEMn37/what-happens-when-you-stop-paying-your-aws-bill)
- [AWS Bill Spike: What to Do in the First Hour \| DevOpsNess](https://www.devopsness.com/blog/aws-bill-spike-first-hour-runbook)
- [AWS Inaccurate Estimated Billing: $1.7 Billion Bug Explained \- Clearline Daily](https://clearlinedaily.com/aws-inaccurate-estimated-billing-bug-explained)