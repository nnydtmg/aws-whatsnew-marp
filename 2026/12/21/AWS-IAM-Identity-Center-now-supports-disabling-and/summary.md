# IAM Identity CenterがIdentity Store APIでユーザーの無効化・有効化をサポート

AWS IAM Identity Center now supports disabling and enabling users through the Identity Store API

**カテゴリ:** What's New
**公開日:** 2026\-12\-18T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-store-disable-enable-users/)

このページでは、AWS What's Newで発表された「AWS IAM Identity Center now supports disabling and enabling users through the Identity Store API」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

IAM Identity Centerでは、UpdateUser APIを用いてユーザーの無効化と有効化をプログラムから実施できるようになりました。本機能は、オフボーディングの自動化や長期休暇時のアクセス停止に適しております。

## このアップデートで何が変わったか

-新機能は、Identity StoreのUpdateUser APIによりIAM Identity Centerのユーザーを無効化および有効化できることです。
-これまではコンソールのみでしたが、AWS SDKおよびAWS CLIからもユーザー状態を管理できます。
-ユーザーを無効化するとAWSアクセスポータルへのアクセスが防止されます。
-本更新は、オフボーディングの自動化や長期休暇中のアクセス停止を行いたいお客様に適しております。

## 対象ユーザー

-新機能は、Identity StoreのUpdateUser APIによりIAM Identity Centerのユーザーを無効化および有効化できることです。
-これまではコンソールのみでしたが、AWS SDKおよびAWS CLIからもユーザー状態を管理できます。
-ユーザーを無効化するとAWSアクセスポータルへのアクセスが防止されます。
-本更新は、オフボーディングの自動化や長期休暇中のアクセス停止を行いたいお客様に適しております。

## 詳細

-新機能は、Identity StoreのUpdateUser APIによりIAM Identity Centerのユーザーを無効化および有効化できることです。
-これまではコンソールのみでしたが、AWS SDKおよびAWS CLIからもユーザー状態を管理できます。
-ユーザーを無効化するとAWSアクセスポータルへのアクセスが防止されます。
-本更新は、オフボーディングの自動化や長期休暇中のアクセス停止を行いたいお客様に適しております。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-store-disable-enable-users/)