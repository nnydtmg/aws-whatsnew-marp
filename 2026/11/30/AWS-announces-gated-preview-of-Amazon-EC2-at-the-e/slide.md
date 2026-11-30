---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon EC2 at the edge がゲート付きプレビューで利用可能に

AWS announces gated preview of Amazon EC2 at the edge

**What's New** | 2026-11-29T16:00:00

---

## 概要

- AWSはAmazon EC2 at the edgeのゲート付きプレビューを発表し、エッジで高性能な仮想ネットワークを実行できるようになりました。
- AWSネットワークのエッジで独自のVirtual Edge NetworkとM8iden-edgeインスタンスを実行でき、ルーティングの完全な制御とパケット処理性能を提供します。
- 本機能は、コンテンツ配信・リアルタイム通信・ネットワークセキュリティ・通信/5G仮想機能などのエッジアプリケーションを運用し、自己管理型コロケーションを置き換え...

---

## 前提・背景

### これまでの課題

Previously, customers running edge applications for content delivery, real-time communication, network security, and telco/5G virtual functions relied on self-managed colocation facilities, which require operational complexity and significant expense

---

### 関連する最近の動向

- **AWS announces gated preview of Amazon EC2 at the edge**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/...

---

## 変更内容・新機能

Use cases:
- Deliver large files such as software updates, AI models, and datasets from instances with local NVMe SSD
- Power real-time communication (voice, video, WebRTC) closer to users
- Terminate high-throughput tunnels (SD-WAN gateways, VPN relays, multicloud gateways)
- Protect and inspect user traffic (DDoS scrubbing, WAF, secure access services)
- Content delivery, network security, telco/5G virtual functions

---

## 効果・メリット

- - Run closer to users at locations where AWS maintains dense peering with ISPs and carrier networks
- - Lower costs by replacing self-managed PoPs, peering routers, and security appliances; eliminate colocation contracts, hardware refresh cycles, and bare-metal management
- - Handle more traffic per instance with line-rate IMIX performance
- - Full control of internet presence with BGP, ECMP, BY

---

## ユースケース

Use cases:
- Deliver large files such as software updates, AI models, and datasets from instances with local NVMe SSD
- Power real-time communication (voice, video, WebRTC) closer to users
- Terminate high-throughput tunnels (SD-WAN gateways, VPN relays, multicloud gateways)
- Protect and inspect us

---

## まとめ

- AWS announces gated preview of Amazon EC2 at the edge について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/announces-amazon-ec2-at-the-edge-preview/)

### 関連情報

- [AWS announces gated preview of Amazon EC2 at the edge](https://aws.amazon.com/about-aws/whats-new/2026/11/announces-amazon-ec2-at-the-edge-preview/)
- [Amazon EC2 at the Edge (Gated Preview)](https://aws.amazon.com/ec2/edge/)
- [Announcing private preview of Amazon EC2 at the edge](https://pages.awscloud.com/ec2-at-the-edge-preview.html)