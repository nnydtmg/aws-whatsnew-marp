---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon CloudWatch LogsのサブスクリプションフィルターがOTLP配信に対応

Amazon CloudWatch Logs subscription filters now support OpenTelemetry Protocol delivery

**What's New** | 2026\-12\-16T08:00:00

---

## 概要

- Amazon CloudWatch LogsのサブスクリプションフィルターがOTLPエンドポイントへの直接配信に対応しました。
- OpenTelemetryを標準とするチームは、カスタム変換なしでログとトレースを迅速に連携できます。

---

## 前提・背景

### 関連する最近の動向

- **Medium**
  Your Datadog Bill Is a Cardinality Problem. AWS Just Changed the Math Deepak Singh In June 2026, Clo...
  [詳細](https://medium.com/@dksingh0429/your-datadog-bill-is-a-cardinality-problem-aws-just-changed-the-math-362d0ee6d6f3)

- **Native OpenTelemetry Metrics in Amazon CloudWatch: A Practical Guide to PromQL Queries \| webhani Blog**
  Amazon CloudWatch now natively i...

---

## 変更内容・新機能

- 新機能は、Amazon CloudWatch Logsのサブスクリプションフィルターが、HTTP経由でOpenTelemetry Protocol（OTLP）エンドポイントへログとトレースを直接配信できるようになったことです。
- CloudWatchはネイティブのOTLP形式で数秒以内に配信し、OpenTelemetry形式以外のログはOTLPログレコードへ変換され、ソースのロググループとストリーム情報が付与されます。
- 本アップデートは、OpenTelemetryを標準化し、選択したバックエンドへOTLPでテレメトリを送信するチームに適しています。

---

## まとめ

- Amazon CloudWatch Logs subscription filters now support OpenTelemetry Protocol delivery について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-logs-otlp-delivery/)

### 関連情報

- [Medium](https://medium.com/@dksingh0429/your-datadog-bill-is-a-cardinality-problem-aws-just-changed-the-math-362d0ee6d6f3)
- [Native OpenTelemetry Metrics in Amazon CloudWatch: A Practical Guide to PromQL Queries \| webhani Blog](https://www.webhani.com/blog/cloudwatch-opentelemetry-metrics-promql-2026)
- [Multi\-Cloud Observability: AWS vs Azure vs GCP \[2026\]](https://tech-insider.org/au/multi-cloud-observability-setup-2026)
- [Datadog vs. AWS CloudWatch: How to Choose in 2026 · Dash0](https://www.dash0.com/comparisons/datadog-vs-cloudwatch)
- [Centralize Logs Across Kubernetes, AWS, and On\-Prem](https://openobserve.ai/blog/centralize-logs-kubernetes-aws-on-prem)