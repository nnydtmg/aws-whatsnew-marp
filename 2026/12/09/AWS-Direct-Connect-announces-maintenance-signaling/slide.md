---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Direct Connectが計画メンテナンス通知用BGPコミュニティを発表

AWS Direct Connect announces maintenance signaling BGP communities

**What's New** | 2026-12-09T08:00:00

---

## 概要

- AWS Direct Connectは計画メンテナンス時にBGPコミュニティで通知し、お客様がルート撤回前にトラフィックをフェイルオーバーできる機能を提供いたします。
- 本機能はすべてのロケーションのプライベート仮想インターフェースおよびトランジット仮想インターフェースでご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **Direct Connect maintenance - AWS Direct Connect**
  [詳細](https://docs.aws.amazon.com/directconnect/latest/UserGuide/dx-maintenance.html)

- **Building Resiliency For AWS Direct Connect Maintenance Events To Mitigate Downtime**
  [詳細](https://aws.amazon.com/blogs/networking-and-content-delivery/building-resiliency-for-aws-direct-connect-maintenance-events-to-mitigate-downtime)

-...

---

## 変更内容・新機能

- 新しい機能は、AWS Direct Connectが計画メンテナンスイベントをBGPコミュニティで通知することです。
- Direct Connectはメンテナンス対象エンドポイントからのルートに7224:2200およびRFC 8326のGRACEFUL_SHUTDOWNコミュニティである65535:0を付与いたします。
- お客様はこれらのコミュニティを照合してルーターを設定し、ルートが広告されている間にトラフィックを再ルーティングできます。
- 本アップデートはAWS Direct Connectをご利用のお客様に有益でございます。
- 特にASパスプリペンドをさまざまな長さでご利用のお客様に適しております。

---

## まとめ

- AWS Direct Connect announces maintenance signaling BGP communities について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/direct-connect-maintenance-bgp/)

### 関連情報

- [Direct Connect maintenance - AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/dx-maintenance.html)
- [Building Resiliency For AWS Direct Connect Maintenance Events To Mitigate Downtime](https://aws.amazon.com/blogs/networking-and-content-delivery/building-resiliency-for-aws-direct-connect-maintenance-events-to-mitigate-downtime)
- [Direct Connect maintenance - AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/dx-maintenance.html#overview-maintenance-prep)
- [AWS Cloud WAN Direct Connect BGP Communities](https://puppyip.com/en/resources/aws-cloud-wan-direct-connect-bgp-community-policy-guide)
- [Cloud Notes: AWS Direct Connect](https://codingpackets.com/blog/cloud-notes-aws-direct-connect)