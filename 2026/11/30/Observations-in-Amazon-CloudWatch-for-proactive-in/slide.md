---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon CloudWatch Observations がプレビューで利用可能に

Observations in Amazon CloudWatch for proactive incident detection (Preview)

**What's New** | 2026-11-29T08:00:00

---

## 概要

- Amazon CloudWatchの新機能Observationsは、テレメトリを継続的に分析して問題をプロアクティブに検出する機能です。
- 本機能は、エンジニアおよびAIエージェントが迅速に根本原因に到達するのに適しています。

---

## 前提・背景

### これまでの課題

Amazon CloudWatchは、サービスとAIエージェントの問題を検出するプロアクティブインテリジェンス機能Observationsを発表しました。アラームは予想した条件しか捕えないため、徐々に悪化するレイテンシ、監視対象外のエラー、環境変更を見落とすことがあります。Observationsはテレメトリを継続的に分析し、各サービスやAIエージェントの正常状態を学習し、観測すべきシグナルを選択してトラフィック変化に応じて適応します。しきい値や検出ルールの管理は不要です。関連する異常をサービス

---

### 関連する最近の動向

- **Observations in Amazon CloudWatch for proactive incident detection (Preview) - AWS**
  [詳細](https://aws.amazon....

---

## 変更内容・新機能

Amazon CloudWatchは、サービスとAIエージェントの問題を検出するプロアクティブインテリジェンス機能Observationsを発表しました。アラームは予想した条件しか捕えないため、徐々に悪化するレイテンシ、監視対象外のエラー、環境変更を見落とすことがあります。Observationsはテレメトリを継続的に分析し、各サービスやAIエージェントの正常状態を学習し、観測すべきシグナルを選択してトラフィック変化に応じて適応します。しきい値や検出ルールの管理は不要です。関連する異常をサービス依存関係、GitHubのコードコンテキスト、最近のデプロイや構成変更を用いてグループ化します。各Observationはシステムのリスク覆蒲範囲でランク付けされ、何が起きているか、どこから始まったか、次に何を確認すべきかを説明します。エンジニアとAIエージェントは生のテレメトリではなくキュレーションされたObservationsから調査を開始できるため、根本原因へより早く到達し、消費トークンも削減できます。CloudWatch Omniでプレビューとして追加料金なしで利用可能です。根本原因と緩和

---

## 効果・メリット

- Amazon CloudWatchは、サービスとAIエージェントの問題を検出するプロアクティブインテリジェンス機能Observationsを発表しました。
- アラームは予想した条件しか捕えないため、徐々に悪化するレイテンシ、監視対象外のエラー、環境変更を見落とすことがあります。
- Observationsはテレメトリを継続的に分析し、各サービスやAIエージェントの正常状態を学習し、観測すべきシグナルを選択してトラフィック変化に応じて適応します。
- しきい値や検出ルールの管理は不要です。
- 関連する異常をサービス依存関係、GitHubのコードコンテキスト、最近のデプロイや構成変更を用いてグループ化します。

---

## まとめ

- Observations in Amazon CloudWatch for proactive incident detection (Preview) について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-observations-preview/)

### 関連情報

- [Observations in Amazon CloudWatch for proactive incident detection (Preview) - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-observations-preview/)
- [Amazon CloudWatch: Monitoring & Observability (2026) - Signisys](https://www.signisys.com/blog/amazon-cloudwatch)
- [Amazon CloudWatch Observations documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-observations.html)
- [CloudWatch Omni supported Regions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-supported-regions.html)