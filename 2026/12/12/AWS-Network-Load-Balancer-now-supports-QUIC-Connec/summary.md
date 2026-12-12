# Network Load Balancer が QUIC Connection ID 暗号化をサポート

AWS Network Load Balancer now supports QUIC Connection ID Encryption

**カテゴリ:** What's New
**公開日:** 2026-12-11T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/nlb-supports-quic-cid-encryption/)

このページでは、AWS What's Newで発表された「AWS Network Load Balancer now supports QUIC Connection ID Encryption」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Network Load BalancerがQUIC Connection ID暗号化をサポートし、セッションのプライバシーを保護できるようになりました。追加料金なしで、NLBがQUICをサポートする各リージョンにてご利用いただけます。

## このアップデートで何が変わったか

- 新機能は、AWS Network Load BalancerによるQUIC Connection ID暗号化のサポートでございます。
- 本機能はQUIC Connection ID内のルーティング情報を暗号化し、セッションのプライバシーを保護いたします。
- NLBが暗号化キーを生成してSecrets Managerに保管し、ターゲットはIETF QUIC-LB仕様に従ってConnection IDを暗号化いたします。
- キーは既定で7日ごとに自動ローテーションされ、ターゲットグループ作成時に本機能を有効にできます。
- 本更新は、接続の追跡防止やバックエンドインフラの秘匿を求めるQUIC利用者に適しております。

## 対象ユーザー

- 新機能は、AWS Network Load BalancerによるQUIC Connection ID暗号化のサポートでございます。
- 本機能はQUIC Connection ID内のルーティング情報を暗号化し、セッションのプライバシーを保護いたします。
- NLBが暗号化キーを生成してSecrets Managerに保管し、ターゲットはIETF QUIC-LB仕様に従ってConnection IDを暗号化いたします。
- キーは既定で7日ごとに自動ローテーションされ、ターゲットグループ作成時に本機能を有効にできます。
- 本更新は、接続の追跡防止やバックエンドインフラの秘匿を求めるQU

## 詳細

- 新機能は、AWS Network Load BalancerによるQUIC Connection ID暗号化のサポートでございます。
- 本機能はQUIC Connection ID内のルーティング情報を暗号化し、セッションのプライバシーを保護いたします。
- NLBが暗号化キーを生成してSecrets Managerに保管し、ターゲットはIETF QUIC-LB仕様に従ってConnection IDを暗号化いたします。
- キーは既定で7日ごとに自動ローテーションされ、ターゲットグループ作成時に本機能を有効にできます。
- 本更新は、接続の追跡防止やバックエンドインフラの秘匿を求めるQUIC利用者に適しております。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/nlb-supports-quic-cid-encryption/)