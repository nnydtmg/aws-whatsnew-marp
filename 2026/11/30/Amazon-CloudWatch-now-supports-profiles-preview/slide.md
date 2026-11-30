---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon CloudWatch がプロファイル機能のプレビュー提供を開始

Amazon CloudWatch now supports profiles (preview)

**What's New** | 2026-11-29T08:00:00

---

## 概要

- Amazon CloudWatchにOpenTelemetryネイティブのプロファイル機能（プレビュー）が追加され、関数単位でCPUとメモリの消費を特定できるようになりました。
- 開発者やAIエージェントがパフォーマンスの根本原因を特定し、コードを最適化する用途に適しています。

---

## 前提・背景

### これまでの課題

AWSはAmazon CloudWatchのプロファイル（プレビュー）を発表しました。OpenTelemetryネイティブのプロファイリングにより、プロセッサ時間とメモリを最も消費する関数を表示できます。実行中アプリケーションのボトルネック特定や遅延のトラブルシューティングは難しい課題でしたが、開発者やAIエージェントがCloudWatchプロファイルを使って特定の関数まで根本原因を特定し、シップ前にコードを事前に最適化できるようになります。フレームグラフで可視化し、OpenTelemetry属

---

### 関連する最近の動向

- **Amazon CloudWatch now supports profiles (preview) - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/202...

---

## 変更内容・新機能

AWSはAmazon CloudWatchのプロファイル（プレビュー）を発表しました。OpenTelemetryネイティブのプロファイリングにより、プロセッサ時間とメモリを最も消費する関数を表示できます。実行中アプリケーションのボトルネック特定や遅延のトラブルシューティングは難しい課題でしたが、開発者やAIエージェントがCloudWatchプロファイルを使って特定の関数まで根本原因を特定し、シップ前にコードを事前に最適化できるようになります。フレームグラフで可視化し、OpenTelemetry属性でフィルタし、2つの時間範囲を比較してデプロイによる回帰を確認できます。Amazon CloudWatch Omniでは自然言語で質問でき、エージェントがプロファイルを解釈して回答します。コーディングエージェントが本番のCPUとメモリ消費を把握して、静的解析ではなく実測値に基づいて最適化できます。プレビュー期間中は追加料金は発生せず、イスラエル（テルアビブ）、中東（バーレーン）、中東（UAE）を除くすべてのAWS商用リージョンで利用可能です。開始方法は、OpenTelemetry互換のプロファ

---

## まとめ

- Amazon CloudWatch now supports profiles (preview) について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-profiles-preview/)

### 関連情報

- [Amazon CloudWatch now supports profiles (preview) - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-profiles-preview/)
- [Amazon CloudWatch now supports OpenTelemetry metrics in public preview - AWS](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-cloudwatch-opentelemetry-metrics)
- [CloudWatch が OpenTelemetry メトリクスをサポート](https://dev.classmethod.jp/articles/cloudwatch-open-telemetry-metrics)
- [Flame graph - Amazon Managed Grafana](https://docs.aws.amazon.com/grafana/latest/userguide/v10-panels-flamegraph.html)
- [Continuous Profiling on AWS](https://hidekazu-konishi.com/entry/continuous_profiling_on_aws.html)