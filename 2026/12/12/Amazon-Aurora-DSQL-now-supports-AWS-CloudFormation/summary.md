# Amazon Aurora DSQLがCDCストリームのAWS CloudFormationに対応

Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams

**カテゴリ:** What's New
**公開日:** 2026-12-11T16:56:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/)

このページでは、AWS What's Newで発表された「Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Aurora DSQLはCDCストリームのCloudFormation管理に対応し、クラスターと同じスタックでコードとして運用できるようになりました。本アップデートは、Infrastructure as CodeでCDCを管理したいお客様やマルチリージョンクラスターをご利用のお客様に適しております。

## このアップデートで何が変わったか

-新機能は、Amazon Aurora DSQLがCDCストリーム向けのAWS CloudFormationに対応したことです。
- AWS::DSQL::Streamリソースにより、CDCストリームをクラスターやKinesisターゲットと同じスタックでコードとして管理できます。
- CDCストリームは、コミットされた変更を1行ごとのJSONレコードとしてアカウント内のKinesisデータストリームへ配信します。
- テンプレートからストリームのARNとIDを他のリソースやスタック出力へ渡せます。
- ストリームのタグはインプレースで更新でき、マルチリージョンクラスターではいずれか1つのリージョンの単一ストリームが全リージョンの変更をキャプチャします。
- 本アップデートは、Aurora DSQLのCDCストリームをコードとして管理したいお客様に適しています。
- マルチリージョンクラスターで変更データキャプチャを運用されるお客様にも有用です。

## 対象ユーザー

-新機能は、Amazon Aurora DSQLがCDCストリーム向けのAWS CloudFormationに対応したことです。
- AWS::DSQL::Streamリソースにより、CDCストリームをクラスターやKinesisターゲットと同じスタックでコードとして管理できます。
- CDCストリームは、コミットされた変更を1行ごとのJSONレコードとしてアカウント内のKinesisデータストリームへ配信します。
- テンプレートからストリームのARNとIDを他のリソースやスタック出力へ渡せます。
- ストリームのタグはインプレースで更新でき、マルチリージョンクラスターではいずれか1つのリージ

## 詳細

-新機能は、Amazon Aurora DSQLがCDCストリーム向けのAWS CloudFormationに対応したことです。
- AWS::DSQL::Streamリソースにより、CDCストリームをクラスターやKinesisターゲットと同じスタックでコードとして管理できます。
- CDCストリームは、コミットされた変更を1行ごとのJSONレコードとしてアカウント内のKinesisデータストリームへ配信します。
- テンプレートからストリームのARNとIDを他のリソースやスタック出力へ渡せます。
- ストリームのタグはインプレースで更新でき、マルチリージョンクラスターではいずれか1つのリージョンの単一ストリームが全リージョンの変更をキャプチャします。
- 本アップデートは、Aurora DSQLのCDCストリームをコードとして管理したいお客様に適しています。
- マルチリージョンクラスターで変更データキャプチャを運用されるお客様にも有用です。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/)