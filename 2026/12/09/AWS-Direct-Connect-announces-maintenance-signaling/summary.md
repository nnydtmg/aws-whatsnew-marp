# AWS Direct Connectが計画メンテナンス通知用BGPコミュニティを発表

AWS Direct Connect announces maintenance signaling BGP communities

**カテゴリ:** What's New
**公開日:** 2026-12-09T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/direct-connect-maintenance-bgp/)

このページでは、AWS What's Newで発表された「AWS Direct Connect announces maintenance signaling BGP communities」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Direct Connectは計画メンテナンス時にBGPコミュニティで通知し、お客様がルート撤回前にトラフィックをフェイルオーバーできる機能を提供いたします。本機能はすべてのロケーションのプライベート仮想インターフェースおよびトランジット仮想インターフェースでご利用いただけます。

## このアップデートで何が変わったか

- 新しい機能は、AWS Direct Connectが計画メンテナンスイベントをBGPコミュニティで通知することです。
- Direct Connectはメンテナンス対象エンドポイントからのルートに7224:2200およびRFC 8326のGRACEFUL_SHUTDOWNコミュニティである65535:0を付与いたします。
- お客様はこれらのコミュニティを照合してルーターを設定し、ルートが広告されている間にトラフィックを再ルーティングできます。
- 本アップデートはAWS Direct Connectをご利用のお客様に有益でございます。
- 特にASパスプリペンドをさまざまな長さでご利用のお客様に適しております。

## 対象ユーザー

- 新しい機能は、AWS Direct Connectが計画メンテナンスイベントをBGPコミュニティで通知することです。
- Direct Connectはメンテナンス対象エンドポイントからのルートに7224:2200およびRFC 8326のGRACEFUL_SHUTDOWNコミュニティである65535:0を付与いたします。
- お客様はこれらのコミュニティを照合してルーターを設定し、ルートが広告されている間にトラフィックを再ルーティングできます。
- 本アップデートはAWS Direct Connectをご利用のお客様に有益でございます。
- 特にASパスプリペンドをさまざまな長さでご利用の

## 詳細

- 新しい機能は、AWS Direct Connectが計画メンテナンスイベントをBGPコミュニティで通知することです。
- Direct Connectはメンテナンス対象エンドポイントからのルートに7224:2200およびRFC 8326のGRACEFUL_SHUTDOWNコミュニティである65535:0を付与いたします。
- お客様はこれらのコミュニティを照合してルーターを設定し、ルートが広告されている間にトラフィックを再ルーティングできます。
- 本アップデートはAWS Direct Connectをご利用のお客様に有益でございます。
- 特にASパスプリペンドをさまざまな長さでご利用のお客様に適しております。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/direct-connect-maintenance-bgp/)