# AWS Certificate ManagerがEssentialsとProプランの一般提供を発表

AWS Certificate Manager announces Essentials and Pro plans

**カテゴリ:** What's New
**公開日:** 2026-11-29T22:30:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/)

このページでは、AWS What's Newで発表された「AWS Certificate Manager announces Essentials and Pro plans」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Certificate ManagerはEssentialsおよびProプランを一般提供いたしました。これにより、マルチアカウント環境の中央セキュリティおよびプラットフォームチームが証明書を一箇所で管理できるようになり、パブリック証明書は追加料金なしでございます。

## このアップデートで何が変わったか

AWS Certificate Manager (ACM) が ACM plans（Essentials / Pro）の一般提供を発表。マルチアカウントAWS環境の中央セキュリティおよびプラットフォームチームが、組織内の複数アカウント・複数リージョンにまたがる証明書を一箇所で確認し、操作できるようになる。以前はアカウントごと・リージョンごとにサインインするか、クロスアカウントスクリプトを自前構築する必要があった。開始方法は、AWS Organizations の管理アカウントから ACM コンソールでプランを選択する。

プランの特徴:
- パブリック証明書、プライベート証明書、インポートした ACM 証明書を一つのインベントリで確認
- メンバーアカウントの ACM 証明書に、各アカウントへサインインせずに操作可能
- AWS Workload Credentials Provider 4.0.1 以降のエンドポイントテレメトリにより、証明書の利用場所を可視化
- Pro プランでは AWS Private CA が直接発行した証明書や、Private CA 自体とその証明書への操作

## 詳細

AWS Certificate Manager (ACM) が ACM plans（Essentials / Pro）の一般提供を発表。マルチアカウントAWS環境の中央セキュリティおよびプラットフォームチームが、組織内の複数アカウント・複数リージョンにまたがる証明書を一箇所で確認し、操作できるようになる。以前はアカウントごと・リージョンごとにサインインするか、クロスアカウントスクリプトを自前構築する必要があった。開始方法は、AWS Organizations の管理アカウントから ACM コンソールでプランを選択する。

プランの特徴:
- パブリック証明書、プライベート証明書、インポートした ACM 証明書を一つのインベントリで確認
- メンバーアカウントの ACM 証明書に、各アカウントへサインインせずに操作可能
- AWS Workload Credentials Provider 4.0.1 以降のエンドポイントテレメトリにより、証明書の利用場所を可視化
- Pro プランでは AWS Private CA が直接発行した証明書や、Private CA 自体とその証明書への操作が追加
- ACM 経由でリクエストするパブリック証明書は追加料金なし（エクスポートして他環境で利用するものを含む）
- AWS Organizations が必要。最小料金や事前約束はなし
- ACM が利用可能なすべてのコマーシャルリージョンで利用可能

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/)