---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Connect Customerがagentic CXデザイナーでOAuth認証を容易に

Amazon Connect Customer makes it easier to authenticate data requests in agentic CX designer

**What's New** | 2026-12-16T17:13:00

---

## 概要

- Amazon Connect Customerは、エージェント型CXデザイナーにおけるデータリクエストでOAuth 2.0を容易にご利用いただけるようにし、認証処理とトークンの再利用を実現いたします。
- 本機能は、ビジネスシステムへ安全に接続したい企業のお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **OAuth implementation - Amazon Connect Customer**
  OAuth implementation Use an OAuth implementation when a data request must obtain an OAuth 2.0 access...
  [詳細](https://docs.aws.amazon.com/connect/latest/adminguide/acxd-data-requests-oauth.html)

- **Data requests - Amazon Connect Customer**
  Data requests Data requests are custom integrations that let agentic CX designer send...

---

## 変更内容・新機能

- 新機能は、エージェント型CXデザイナーのデータリクエストでOAuth 2.0を容易にご利用いただけるようになることです。
- 本機能により、お客様体験をビジネスシステムへ安全に接続できるようになります。
- OAuthデータリクエストを外部またはMCPデータリクエストに関連付けることができます。
- Connect Customerが認証を処理し、同一のOAuth設定を使用するデータリクエスト間でキャッシュされたトークンを再利用いたします。
- 本アップデートは、エージェント型CXデザイナーでデータリクエストの認証を行う企業のお客様に適しております。
- 注文状況、アカウント詳細、または請求情報をビジネスシステムから取得する必要があるお客様にとって有用です。

---

## まとめ

- Amazon Connect Customer makes it easier to authenticate data requests in agentic CX designer について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-connect-customer-agentic-cx-oauth/)

### 関連情報

- [OAuth implementation - Amazon Connect Customer](https://docs.aws.amazon.com/connect/latest/adminguide/acxd-data-requests-oauth.html)
- [Data requests - Amazon Connect Customer](https://docs.aws.amazon.com/connect/latest/adminguide/acxd-data-requests.html)
- [Amazon Connect Agentic CX Designer Guide (2026): Nodes, Setup & Best Practices](https://techgyan360.com/blog/amazon-connect-agentic-cx-designer)
- [Amazon Connect Adds Agentic AI for Customer Service | Wisevoter](https://wisevoter.com/world/us/2026/12/01/amazon-connect-agentic-ai-customer-service)
- [Amazon Connect Customer now enables you to use flow modules in agentic CX designer - AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/agentic-cx-designer-flow-modules)