---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Systems Manager Cloud Extensionsが一般提供開始

AWS Systems Manager Cloud Extensions is now generally available

**What's New** | 2026-11-29T08:00:00

---

## 概要

- AWS Systems Manager Cloud Extensionsが一般提供となり、Lambdaおよびコンテナ上でローカルキャッシュによる高速なAWSサービス呼び出しを実現いたします。
- 追加料金なしですべての商用リージョンでご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **AWS Systems Manager Cloud Extensions is now generally available - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-cloud-extensions-ga/)

- **Using Parameter Store parameters in AWS Lambda functions**
  [詳細](https://docs.aws.amazon.com/systems-manager/latest/userguide/ps-integration-lambda-extensions.html)

- **Caching data and configuration settin...

---

## 変更内容・新機能

- AWS Systems Manager Cloud Extensionsが一般提供開始となりました。
- AWSが作成したロジックをコンピューティング環境で直接実行する軽量コンポーネントでございます。
- AWS Lambda関数およびOCI準拠のコンテナワークロード上でアプリケーションと並行して動作いたします。
- AWSサービス呼び出しをローカルキャッシュからマイクロ秒で応答し、ネットワーク往復を削減いたします。
- Parameter Storeのローカルキャッシュやダウンタイムなしのシークレット管理にご利用いただけます。
- コンソール、CLI、CloudFormation、CDK、AIエージェントで管理でき、追加料金はございません。
- 本アップデートはLambdaやOCI準拠コンテナでAWSサービスをご利用のお客様に適しております。
- 各AWSサービスチームが拡張機能を構築・維持し、キャッシュ、リクエスト制限、ネットワーク不可用時の静的安定性に関するベストプラクティスを適用します。
- 拡張機能をプロファイルにグループ化し、機能を承認し、自動更新または特定バージョン固

---

## 効果・メリット

- - AWS Systems Manager Cloud Extensionsが一般提供開始となりました。
- - AWSが作成したロジックをコンピューティング環境で直接実行する軽量コンポーネントでございます。
- - AWS Lambda関数およびOCI準拠のコンテナワークロード上でアプリケーションと並行して動作いたします。

---

## まとめ

- AWS Systems Manager Cloud Extensions is now generally available について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-cloud-extensions-ga/)

### 関連情報

- [AWS Systems Manager Cloud Extensions is now generally available - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-cloud-extensions-ga/)
- [Using Parameter Store parameters in AWS Lambda functions](https://docs.aws.amazon.com/systems-manager/latest/userguide/ps-integration-lambda-extensions.html)
- [Caching data and configuration settings with AWS Lambda extensions](https://aws.amazon.com/blogs/compute/caching-data-and-configuration-settings-with-aws-lambda-extensions)
- [AWS Systems Manager Cloud Extensions](https://aws.amazon.com/systems-manager/cloudextensions/)
- [AWS Systems Manager Cloud Extensions User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/cloud-extensions.htm)