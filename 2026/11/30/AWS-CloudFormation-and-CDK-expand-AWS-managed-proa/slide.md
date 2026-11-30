---
marp: true
theme: aws-whatsnew
paginate: true
---

# CloudFormationとCDKがデータ保護・事業継続向けプロアクティブコントロールを拡充

AWS CloudFormation and CDK expand AWS-managed proactive controls for data protection and business continuity

**What's New** | 2026-11-30T06:00:00

---

## 概要

- AWS CloudFormationとAWS CDKに、データ保護と事業継続のための88個の新しいプロアクティブコントロールが追加されました。
- 本機能は、デプロイメントミスを防ぎたい開発者やAIエージェント、および組織にとって有益です。

---

## 前提・背景

### 関連する最近の動向

- **Proactive controls - AWS Prescriptive Guidance**
  [詳細](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-security-controls/proactive-controls.html)

- **GitHub - aws-samples/aws-control-tower-controls-cdk**
  [詳細](https://github.com/aws-samples/aws-control-tower-controls-cdk)

- **Proactive controls - AWS Prescriptive Guidance**
  [詳細](https://docs.aws.amazon.com/pre...

---

## 変更内容・新機能

- AWS CloudFormationとAWS CDKは、データ保護と事業継続のための88個の新しいAWS管理プロアクティブコントロールをサポートするようになりました。
- これらのコントロールは、データの削除や稼働中のアプリケーションの中断といった一般的なデプロイメントミスを防ぐのに役立ちます。
- リソースがまだ使用中かどうかを確認するデータ保護コントロールは、すべてのアカウントでデフォルトでWarnモードで有効になっています。
- Warnモードでは検出結果を報告してデプロイが続行され、Failモードではリソース変更前にデプロイが停止されます。
- 本機能は追加料金なしで、AWS中国リージョンを除くCloudFormationがサポートされているすべてのAWSリージョンでご利用いただけます。
- 本アップデートは、CloudFormationおよびAWS CDKでデプロイする開発者およびAIエージェントに適しています。
- データ保護と事業継続を強化したい組織にとって有益です。

---

## まとめ

- AWS CloudFormation and CDK expand AWS-managed proactive controls for data protection and business continuity について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/)

### 関連情報

- [Proactive controls - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-security-controls/proactive-controls.html)
- [GitHub - aws-samples/aws-control-tower-controls-cdk](https://github.com/aws-samples/aws-control-tower-controls-cdk)
- [Proactive controls - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-security-controls/proactive-controls.md)
- [Proactive strategies for cyber resilience and business continuity on AWS | AWS Public Sector Blog](https://aws.amazon.com/blogs/publicsector/proactive-strategies-for-cyber-resilience-and-business-continuity-on-aws)
- [How AWS Control Tower users can proactively verify compliance in AWS CloudFormation stacks | AWS Cloud Operations Blog](https://aws.amazon.com/blogs/mt/how-aws-control-tower-users-can-proactively-verify-compliance-in-aws-cloudformation-stacks)