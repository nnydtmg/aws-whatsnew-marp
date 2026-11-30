# Amazon CloudWatch Observations がプレビューで利用可能に

Observations in Amazon CloudWatch for proactive incident detection (Preview)

**カテゴリ:** What's New
**公開日:** 2026-11-29T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-observations-preview/)

このページでは、AWS What's Newで発表された「Observations in Amazon CloudWatch for proactive incident detection (Preview)」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon CloudWatchの新機能Observationsは、テレメトリを継続的に分析して問題をプロアクティブに検出する機能です。本機能は、エンジニアおよびAIエージェントが迅速に根本原因に到達するのに適しています。

## このアップデートで何が変わったか

Amazon CloudWatchは、サービスとAIエージェントの問題を検出するプロアクティブインテリジェンス機能Observationsを発表しました。アラームは予想した条件しか捕えないため、徐々に悪化するレイテンシ、監視対象外のエラー、環境変更を見落とすことがあります。Observationsはテレメトリを継続的に分析し、各サービスやAIエージェントの正常状態を学習し、観測すべきシグナルを選択してトラフィック変化に応じて適応します。しきい値や検出ルールの管理は不要です。関連する異常をサービス依存関係、GitHubのコードコンテキスト、最近のデプロイや構成変更を用いてグループ化します。各Observationはシステムのリスク覆蒸範囲でランク付けされ、何が起きているか、どこから始まったか、次に何を確認すべきかを説明します。エンジニアとAIエージェントは生のテレメトリではなくキュレーションされたObservationsから調査を開始できるため、根本原因へより早く到達し、消費トークンも削減できます。CloudWatch Omniでプレビューとして追加料金なしで利用可能です。根本原因と緩和

## 対象ユーザー

Amazon CloudWatchは、サービスとAIエージェントの問題を検出するプロアクティブインテリジェンス機能Observationsを発表しました。アラームは予想した条件しか捕えないため、徐々に悪化するレイテンシ、監視対象外のエラー、環境変更を見落とすことがあります。Observationsはテレメトリを継続的に分析し、各サービスやAIエージェントの正常状態を学習し、観測すべきシグナルを選択してトラフィック変化に応じて適応します。しきい値や検出ルールの管理は不要です。関連する異常をサービス依存関係、GitHubのコードコンテキスト、最近のデプロイや構成変更を用いてグループ化します。各Ob

## 詳細

Amazon CloudWatchは、サービスとAIエージェントの問題を検出するプロアクティブインテリジェンス機能Observationsを発表しました。アラームは予想した条件しか捕えないため、徐々に悪化するレイテンシ、監視対象外のエラー、環境変更を見落とすことがあります。Observationsはテレメトリを継続的に分析し、各サービスやAIエージェントの正常状態を学習し、観測すべきシグナルを選択してトラフィック変化に応じて適応します。しきい値や検出ルールの管理は不要です。関連する異常をサービス依存関係、GitHubのコードコンテキスト、最近のデプロイや構成変更を用いてグループ化します。各Observationはシステムのリスク覆蒸範囲でランク付けされ、何が起きているか、どこから始まったか、次に何を確認すべきかを説明します。エンジニアとAIエージェントは生のテレメトリではなくキュレーションされたObservationsから調査を開始できるため、根本原因へより早く到達し、消費トークンも削減できます。CloudWatch Omniでプレビューとして追加料金なしで利用可能です。根本原因と緩和手段を自動的に特定するにはAWS DevOps AgentまたはResolveAIなどのAWSパートナーエージェントを設定します。Kiro、Claude Code、Cursor、CodexなどのコーディングエージェントもObservationsから調査を開始できます。PagerDutyやSlackに接続して新規Observationの通知も受けられます。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-observations-preview/)