---
marp: true
theme: aws-whatsnew
paginate: true
---

# Network Load Balancer が QUIC Connection ID 暗号化をサポート

AWS Network Load Balancer now supports QUIC Connection ID Encryption

**What's New** | 2026-12-11T08:00:00

---

## 概要

- AWS Network Load BalancerがQUIC Connection ID暗号化をサポートし、セッションのプライバシーを保護できるようになりました。
- 追加料金なしで、NLBがQUICをサポートする各リージョンにてご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **Document history for Network Load Balancers - Elastic Load Balancing**
  [詳細](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/doc-history.html)

- **AWS NLB – Network Load Balancer Features & Use Cases [2026]**
  [詳細](https://jayendrapatil.com/aws-elb-network-load-balancer)

- **Securing autonomous fleet communications at scale with mTLS over QUIC using Network L...

---

## 変更内容・新機能

- 新機能は、AWS Network Load BalancerによるQUIC Connection ID暗号化のサポートでございます。
- 本機能はQUIC Connection ID内のルーティング情報を暗号化し、セッションのプライバシーを保護いたします。
- NLBが暗号化キーを生成してSecrets Managerに保管し、ターゲットはIETF QUIC-LB仕様に従ってConnection IDを暗号化いたします。
- キーは既定で7日ごとに自動ローテーションされ、ターゲットグループ作成時に本機能を有効にできます。
- 本更新は、接続の追跡防止やバックエンドインフラの秘匿を求めるQUIC利用者に適しております。

---

## まとめ

- AWS Network Load Balancer now supports QUIC Connection ID Encryption について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/nlb-supports-quic-cid-encryption/)

### 関連情報

- [Document history for Network Load Balancers - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/doc-history.html)
- [AWS NLB – Network Load Balancer Features & Use Cases [2026]](https://jayendrapatil.com/aws-elb-network-load-balancer)
- [Securing autonomous fleet communications at scale with mTLS over QUIC using Network Load Balancer passthrough](https://aws.amazon.com/blogs/networking-and-content-delivery/securing-autonomous-fleet-communications-at-scale-with-mtls-over-quic-using-network-load-balancer-passthrough)