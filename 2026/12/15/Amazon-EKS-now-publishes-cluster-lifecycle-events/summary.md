# Amazon EKSがクラスターライフサイクルイベントをAmazon EventBridgeへ公開

Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge

**カテゴリ:** What's New
**公開日:** 2026-12-14T22:30:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/)

このページでは、AWS What's Newで発表された「Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon EKSはクラスターライフサイクルイベントをAmazon EventBridgeへ自動公開するようになりました。クラスター管理者およびプラットフォームチームは、変更の監視と自動対応を容易に行えます。Amazon EKSはクラスターの作成・更新・削除時、およびプラットフォームバージョンの更新やKubernetesバージョンの自動アップグレード時にEventBridgeへイベントを公開します。EKS APIのポーリングなしで変更の監視・関係者への通知・自動対応が可能です。このイベントはAmazon EKSが利用可能なすべての商用AWSリージョンおよびAWS GovCloud (US)リージョンで利用可能で、追加費用なしで自動公開されます。

## このアップデートで何が変わったか

Amazon Elastic Kubernetes Service (Amazon EKS) は、クラスターの作成・更新・削除時、およびAmazon EKSがクラスターのプラットフォームバージョンを更新したりKubernetesバージョンを自動アップグレードしたりする際に、Amazon EventBridgeへイベントを公開するようになりました。これらのイベントにより、クラスター管理者やプラットフォームチームは、Amazon EKS APIをポーリングせずにクラスター変更を監視し、適切な所有者にアラートし、自動的に対応できます。

Amazon EKSはコントロールプレーンの管理の一環として、セキュリティ修正や機能強化を含む新しいプラットフォームバージョンを定期的にロールアウトし、標準サポートまたは拡張サポートの終了に達したクラスターを自動アップグレードします。EventBridgeのこれらのイベントにより、ユーザー自身が行うクラスター変更と並べて、これらの自動更新も追跡できます。

## 対象ユーザー

Amazon Elastic Kubernetes Service (Amazon EKS) は、クラスターの作成・更新・削除時、およびAmazon EKSがクラスターのプラットフォームバージョンを更新したりKubernetesバージョンを自動アップグレードしたりする際に、Amazon EventBridgeへイベントを公開するようになりました。これらのイベントにより、クラスター管理者やプラットフォームチームは、Amazon EKS APIをポーリングせずにクラスター変更を監視し、適切な所有者にアラートし、自動的に対応できます。

## 活用シーン

例えばトラブルシューティング時には、プラットフォームバージョン更新やその他のクラスター変更をアプリケーション変更と並列で確認できるため、原因の特定が簡単になります。また、エンドポイントアクセスやロギングなどのセキュリティ設定がクラスター更新で変わった場合に、セキュリティチームへ自動通知することもできます。

## 詳細

Amazon Elastic Kubernetes Service (Amazon EKS) は、クラスターの作成・更新・削除時、およびAmazon EKSがクラスターのプラットフォームバージョンを更新したりKubernetesバージョンを自動アップグレードしたりする際に、Amazon EventBridgeへイベントを公開するようになりました。これらのイベントにより、クラスター管理者やプラットフォームチームは、Amazon EKS APIをポーリングせずにクラスター変更を監視し、適切な所有者にアラートし、自動的に対応できます。

Amazon EKSはコントロールプレーンの管理の一環として、セキュリティ修正や機能強化を含む新しいプラットフォームバージョンを定期的にロールアウトし、標準サポートまたは拡張サポートの終了に達したクラスターを自動アップグレードします。EventBridgeのこれらのイベントにより、ユーザー自身が行うクラスター変更と並べて、これらの自動更新も追跡できます。

例えばトラブルシューティング時には、プラットフォームバージョン更新やその他のクラスター変更をアプリケーション変更と並列で確認できるため、原因の特定が簡単になります。また、エンドポイントアクセスやロギングなどのセキュリティ設定がクラスター更新で変わった場合に、セキュリティチームへ自動通知することもできます。

これらのイベントはAmazon EKSが利用可能なすべての商用AWSリージョンおよびAWS GovCloud (US)リージョンで利用可能です。Amazon EKSは追加費用なしでこれらのイベントをAmazon EventBridgeへ自動公開します。開始するには、Amazon EKSイベントにマッチするAmazon EventBridgeのルールを作成します。詳細はAmazon EKSユーザーガイドのCluster lifecycle eventsおよびManaged update eventsを参照してください。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/)