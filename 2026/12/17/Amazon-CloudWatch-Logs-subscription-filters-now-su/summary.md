# Amazon CloudWatch LogsのサブスクリプションフィルターがOTLP配信に対応

Amazon CloudWatch Logs subscription filters now support OpenTelemetry Protocol delivery

**カテゴリ:** What's New
**公開日:** 2026\-12\-16T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-logs-otlp-delivery/)

このページでは、AWS What's Newで発表された「Amazon CloudWatch Logs subscription filters now support OpenTelemetry Protocol delivery」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon CloudWatch LogsのサブスクリプションフィルターがOTLPエンドポイントへの直接配信に対応しました。OpenTelemetryを標準とするチームは、カスタム変換なしでログとトレースを迅速に連携できます。

## このアップデートで何が変わったか

- 新機能は、Amazon CloudWatch Logsのサブスクリプションフィルターが、HTTP経由でOpenTelemetry Protocol（OTLP）エンドポイントへログとトレースを直接配信できるようになったことです。
- CloudWatchはネイティブのOTLP形式で数秒以内に配信し、OpenTelemetry形式以外のログはOTLPログレコードへ変換され、ソースのロググループとストリーム情報が付与されます。
- 本アップデートは、OpenTelemetryを標準化し、選択したバックエンドへOTLPでテレメトリを送信するチームに適しています。

## 詳細

- 新機能は、Amazon CloudWatch Logsのサブスクリプションフィルターが、HTTP経由でOpenTelemetry Protocol（OTLP）エンドポイントへログとトレースを直接配信できるようになったことです。
- CloudWatchはネイティブのOTLP形式で数秒以内に配信し、OpenTelemetry形式以外のログはOTLPログレコードへ変換され、ソースのロググループとストリーム情報が付与されます。
- 本アップデートは、OpenTelemetryを標準化し、選択したバックエンドへOTLPでテレメトリを送信するチームに適しています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-logs-otlp-delivery/)