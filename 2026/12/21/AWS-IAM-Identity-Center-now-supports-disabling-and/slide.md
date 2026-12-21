---
marp: true
theme: aws-whatsnew
paginate: true
---

# IAM Identity CenterがIdentity Store APIでユーザーの無効化・有効化をサポート

AWS IAM Identity Center now supports disabling and enabling users through the Identity Store API

**What's New** | 2026\-12\-18T08:00:00

---

## 概要

- IAM Identity Centerでは、UpdateUser APIを用いてユーザーの無効化と有効化をプログラムから実施できるようになりました。
- 本機能は、オフボーディングの自動化や長期休暇時のアクセス停止に適しております。

---

## 前提・背景

### これまでの課題

-新機能は、Identity StoreのUpdateUser APIによりIAM Identity Centerのユーザーを無効化および有効化できることです。
-これまではコンソールのみでしたが、AWS SDKおよびAWS CLIからもユーザー状態を管理できます。
-ユーザーを無効化するとAWSアクセスポータルへのアクセスが防止されます。
-本更新は、オフボーディングの自動化や長期休暇中のアクセス停止を行いたいお客様に適しております。

---

### 関連する最近の動向

- **Align Your IAM Identity Center Usernames for a Seamless SCIM Migration \| AWS Builder Center**
  Align Your IAM Identity Center Usernames for...

---

## 変更内容・新機能

-新機能は、Identity StoreのUpdateUser APIによりIAM Identity Centerのユーザーを無効化および有効化できることです。
-これまではコンソールのみでしたが、AWS SDKおよびAWS CLIからもユーザー状態を管理できます。
-ユーザーを無効化するとAWSアクセスポータルへのアクセスが防止されます。
-本更新は、オフボーディングの自動化や長期休暇中のアクセス停止を行いたいお客様に適しております。

---

## まとめ

- AWS IAM Identity Center now supports disabling and enabling users through the Identity Store API について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-store-disable-enable-users/)

### 関連情報

- [Align Your IAM Identity Center Usernames for a Seamless SCIM Migration \| AWS Builder Center](https://builder.aws.com/content/3HjANNdi31tpulcGfCDcyZenO9I/align-your-iam-identity-center-usernames-for-a-seamless-scim-migration)
- [AWS IAM Identity Center now supports optimistic locking for users and groups in its identity store \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/iam-identity-store-optimistic-locking)
- [Welcome \- Identity Store](https://docs.aws.amazon.com/singlesignon/latest/IdentityStoreAPIReference/Welcome.html)
- [Federate AWS IAM Identity Center with Microsoft Entra ID](https://startwithidentity.com/recipes/aws-iam-identity-center-federation)
- [Attribute Amazon Bedrock Cost to IAM Identity Center Users \| AWS Builder Center](https://builder.aws.com/content/3HVBEa7aXJgWBLRgYa1LCBsfogO/attribute-amazon-bedrock-cost-to-iam-identity-center-users)