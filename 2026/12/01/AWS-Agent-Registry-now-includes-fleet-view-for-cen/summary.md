# AWS Agent Registryにフリートビューが追加、一元的なエージェント統治が可能に

AWS Agent Registry now includes fleet view for centralized agent governance

**カテゴリ:** What's New
**公開日:** 2026-12-01T16:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/)

このページでは、AWS What's Newで発表された「AWS Agent Registry now includes fleet view for centralized agent governance」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Agent Registryに、組織全体のエージェントを一元的に把握し統治できるフリートビューが追加されました。本機能は、集中的なエージェントガバナンスを必要とするプラットフォーム管理者に適しています。

## このアップデートで何が変わったか

AWS Agent Registryにフリートビューが追加されました。プラットフォーム管理者はAWS組織全体で稼働するすべてのエージェントを一画面で確認できます。リスクシグナルの表示、ワンクリック隔離、検出ポリシーの設定が可能です。Registryは既にAgentCore RuntimeおよびAgentCore Gateway上のエージェントを自動検出しており、フリートビューによりAmazon Quick、Amazon EKS、AWS DevOps Agent上のエージェントも対象となります。EKSエージェントはデプロイに予約ラベルを追加して宣言します。AWS Continuumとの統合により、登録されていないシャドウエージェントも表示できます（プレビュー）。各エージェントのレコードにはAWS IAM Workload Identity（プレビュー）のワークロードID、コストと使用量（プレビュー）も表示されます。管理者は組織独自のリスクデータを各エージェントのレコードに追加し、承認ワークフローで本番移行を判断できます。問題のあるAgentCore Runtimeエージェントはワンクリッ

## 対象ユーザー

AWS Agent Registryにフリートビューが追加されました。プラットフォーム管理者はAWS組織全体で稼働するすべてのエージェントを一画面で確認できます。リスクシグナルの表示、ワンクリック隔離、検出ポリシーの設定が可能です。Registryは既にAgentCore RuntimeおよびAgentCore Gateway上のエージェントを自動検出しており、フリートビューによりAmazon Quick、Amazon EKS、AWS DevOps Agent上のエージェントも対象となります。EKSエージェントはデプロイに予約ラベルを追加して宣言します。AWS Continuumとの統合により

## 詳細

AWS Agent Registryにフリートビューが追加されました。プラットフォーム管理者はAWS組織全体で稼働するすべてのエージェントを一画面で確認できます。リスクシグナルの表示、ワンクリック隔離、検出ポリシーの設定が可能です。Registryは既にAgentCore RuntimeおよびAgentCore Gateway上のエージェントを自動検出しており、フリートビューによりAmazon Quick、Amazon EKS、AWS DevOps Agent上のエージェントも対象となります。EKSエージェントはデプロイに予約ラベルを追加して宣言します。AWS Continuumとの統合により、登録されていないシャドウエージェントも表示できます（プレビュー）。各エージェントのレコードにはAWS IAM Workload Identity（プレビュー）のワークロードID、コストと使用量（プレビュー）も表示されます。管理者は組織独自のリスクデータを各エージェントのレコードに追加し、承認ワークフローで本番移行を判断できます。問題のあるAgentCore RuntimeエージェントはワンクリックまたはAPIで隔離でき、実行中セッションを終了し新規セッションをブロックします。検出ポリシーでチームごとのエージェント発見範囲を制御できます。フリートビューはAWS Agent Registryが利用可能なすべてのAWSリージョンで一般提供されています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/)