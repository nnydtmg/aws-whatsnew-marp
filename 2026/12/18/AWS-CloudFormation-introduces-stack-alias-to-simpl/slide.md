---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS CloudFormationがスタックエイリアスを導入しスタック名の変更を簡素化

AWS CloudFormation introduces stack alias to simplify stack renaming

**What's New** | 2026\-12\-17T22:00:00

---

## 概要

- AWS CloudFormationにスタックエイリアスが導入され、リソースを再作成せずにスタック名を変更できるようになりました。
- 本機能は命名規則の変更や組織再編を行うお客様に適しています。

---

## 前提・背景

### 関連する最近の動向

- **Release AWS SDK for Java v2 2.59.1 · aws/aws\-sdk\-java\-v2 \| Fernando Piñero Estrada**
  CloudFormation can now answer to a name you’d actually put in a runbook. The ARN may still contain t...
  [詳細](https://www.linkedin.com/posts/fernando-pi%C3%B1ero-estrada-30a18b252_release-aws-sdk-for-java-v2-2591-aws-activity-7527284343061282816-eR7t)

- **CloudFormation "already exists i...

---

## 変更内容・新機能

-新機能は、管理するリソースに触れずにスタックの名前を変更できるスタックエイリアスです。
-既存のスタックに新しい名前を一度の手順で付与でき、何度でも更新できます。
-エイリアスはスタック作成以外のCloudFormation操作でスタック名の代わりに使用できます。
-リソース、テンプレート、デプロイ履歴は変更されず、両方の名前が引き続き有効です。
-本更新は新しい命名規則の採用やチーム構成への合わせ込みを行う組織に適しています。
-会社合併や再編後にスタック名を揃えたいお客様にも有用です。

---

## まとめ

- AWS CloudFormation introduces stack alias to simplify stack renaming について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudformation-stack-aliases/)

### 関連情報

- [Release AWS SDK for Java v2 2.59.1 · aws/aws\-sdk\-java\-v2 \| Fernando Piñero Estrada](https://www.linkedin.com/posts/fernando-pi%C3%B1ero-estrada-30a18b252_release-aws-sdk-for-java-v2-2591-aws-activity-7527284343061282816-eR7t)
- [CloudFormation "already exists in stack": fix named resources](https://cloudconsole.dev/errors/cloudformation-resource-already-exists)
- [AWS \| OX docs](https://docs.ox.security/ox-integrations/3rd-party-integrations/cloud-security/aws-1)
- [How to Create Your First AWS CloudFormation Stack \(2026\)](https://www.rabinarayanpatra.com/blogs/create-your-first-cloudformation-stack)
- [Can You Statically Specify AWS::StackName in a CloudFormation Template? \| Pseudo Parameter Guide — codegenes.net](https://www.codegenes.net/blog/is-it-possible-to-statically-specify-aws-stackname-inside-a-cloudformation-template)