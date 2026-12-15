---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon EKSがクラスターライフサイクルイベントをAmazon EventBridgeへ公開

Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge

**What's New** | 2026-12-14T22:30:00

---

## 概要

- Amazon EKSはクラスターライフサイクルイベントをAmazon EventBridgeへ自動公開するようになりました。
- クラスター管理者およびプラットフォームチームは、変更の監視と自動対応を容易に行えます。
- Amazon EKSはクラスターの作成・更新・削除時、およびプラットフォームバージョンの更新やKubernetesバージョンの自動アップグレード時にEventBridgeへイベントを公開します。
- EKS APIのポーリングなしで変更の監視・関係者への通知・自動対応が可能...

---

## 前提・背景

### 関連する最近の動向

- **Amazon Elastic Kubernetes Service events - Amazon EventBridge**
  [詳細](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-eks.html)

- **End of support notifications and enhanced discoverability for Amazon EKS | Containers**
  [詳細](https://aws.amazon.com/blogs/containers/end-of-support-notifications-and-enhanced-discoverability-for-amazon-eks)

- **Cluster lifecycle e...

---

## 変更内容・新機能

Amazon Elastic Kubernetes Service (Amazon EKS) は、クラスターの作成・更新・削除時、およびAmazon EKSがクラスターのプラットフォームバージョンを更新したりKubernetesバージョンを自動アップグレードしたりする際に、Amazon EventBridgeへイベントを公開するようになりました。これらのイベントにより、クラスター管理者やプラットフォームチームは、Amazon EKS APIをポーリングせずにクラスター変更を監視し、適切な所有者にアラートし、自動的に対応できます。

Amazon EKSはコントロールプレーンの管理の一環として、セキュリティ修正や機能強化を含む新しいプラットフォームバージョンを定期的にロールアウトし、標準サポートまたは拡張サポートの終了に達したクラスターを自動アップグレードします。EventBridgeのこれらのイベントにより、ユーザー自身が行うクラスター変更と並べて、これらの自動更新も追跡できます。

---

## ユースケース

例えばトラブルシューティング時には、プラットフォームバージョン更新やその他のクラスター変更をアプリケーション変更と並列で確認できるため、原因の特定が簡単になります。また、エンドポイントアクセスやロギングなどのセキュリティ設定がクラスター更新で変わった場合に、セキュリティチームへ自動通知することもできます。

---

## まとめ

- Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/)

### 関連情報

- [Amazon Elastic Kubernetes Service events - Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-eks.html)
- [End of support notifications and enhanced discoverability for Amazon EKS | Containers](https://aws.amazon.com/blogs/containers/end-of-support-notifications-and-enhanced-discoverability-for-amazon-eks)
- [Cluster lifecycle events](https://docs.aws.amazon.com/eks/latest/userguide/eks-events-cluster-lifecycle.html)
- [Managed update events](https://docs.aws.amazon.com/eks/latest/userguide/eks-events-managed-update.html)