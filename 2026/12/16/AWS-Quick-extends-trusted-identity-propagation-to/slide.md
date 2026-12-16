---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS QuickがIAMフェデレーションユーザー向けにTrusted Identity Propagationを拡張

AWS Quick extends trusted identity propagation to IAM-federated users

**What's New** | 2026-12-15T18:52:00

---

## 概要

- AWS QuickはIAMフェデレーションユーザー向けの信頼されたID伝播をサポートし、ユーザー単位の権限適用を可能にいたします。
- 本機能はQuick Essential、Professional、Enterpriseプランのお客様にご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **News | Cloud Least Privilege**
  AWS extends trusted identity propagation to IAM federation and IAM Roles Anywhere AWS said on 23 Nov...
  [詳細](https://cloudleastprivilege.com/news)

- **AWS extends trusted identity propagation to IAM federation across…**
  AWS extends trusted identity propagation to IAM federation across analytics services AWS announced o...
  [詳細](https://lets...

---

## 変更内容・新機能

- AWS QuickはIAMフェデレーションユーザー向けの信頼されたID伝播を新たにサポートいたします。
- Amazon RedshiftおよびAmazon AthenaコネクタやAmazon Bedrockマネージドナレッジベース利用時に、各ユーザーのIDがリクエストとともに渡されます。
- AWS CloudTrailはどのユーザーがリクエストを行ったかを記録いたします。
- Lake Formationで管理されるデータでは、テーブルおよびカラムレベルの権限がそのユーザーに適用されます。
- お客様は既存のIAMフェデレーション設定を維持したままデータガバナンスを分析およびAI体験に拡張できます。
- 本機能はIAMおよびIdCをご利用のAWS Quick Essential、Professional、Enterpriseプランのお客様に適しております。

---

## まとめ

- AWS Quick extends trusted identity propagation to IAM-federated users について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-extends-trusted-identity-propagation-iam-federated-users/)

### 関連情報

- [News | Cloud Least Privilege](https://cloudleastprivilege.com/news)
- [AWS extends trusted identity propagation to IAM federation across…](https://letsdatascience.com/news/aws-extends-trusted-identity-propagation-to-iam-federation-a-8dcf35d1)
- [AWS extends trusted identity propagation beyond Identity Center - Venture Atlas](https://www.ventureatlas.org/news/2026-11-25-aws-iam-trusted-identity)
- [AWS Expands Trusted Identity Propagation to Federation and Workloads | Codiatech](https://codiatech.com/en/blog/aws-iam-trusted-identity-propagation)
- [Can re:Invent 2026's data-for-agents features use FSx for ONTAP data without copying it? - DEV Community](https://practicaldev-herokuapp-com.freetls.fastly.net/aws-builders/can-reinvent-2026s-data-for-agents-features-use-fsx-for-ontap-data-without-copying-it-ae9)