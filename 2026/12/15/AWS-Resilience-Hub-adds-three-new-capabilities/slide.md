---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Resilience Hubがカスタムテストテンプレートなど3つの新機能を追加

AWS Resilience Hub adds three new capabilities

**What's New** | 2026-12-14T08:00:00

---

## 概要

- AWS Resilience Hubにカスタムテストテンプレート、カスタムレジリエンススコア、およびAWS Lambda関数の依存関係検出が追加されました。
- 本アップデートは、プラットフォームエンジニアリングチームおよびサイト信頼性チームに適しております。

---

## 前提・背景

### 関連する最近の動向

- **Document history for the AWS Resilience Hub User Guide**
  [詳細](https://alb.prod.www.docs.aws.a2z.com/resilience-hub/latest/userguide/doc-history.html)

- **[レポート] AWS Resilience Hub によるレジリエンスの運用化 #AWSreInvent #COP367**
  [詳細](https://dev.classmethod.jp/articles/reinvent2026-report-cop367)

- **Available tests - AWS Resilience Hub**
  [詳細](https://docs.aws.amazon.com/resilience-...

---

## 変更内容・新機能

- 新機能は、カスタムテストテンプレート、カスタムレジリエンススコア、およびAWS Lambda関数向けの依存関係検出でございます。
- カスタムテストテンプレートでは、AWS Fault Injection Serviceの障害アクションを選択し、タイムライン上に配置して独自のテストを構築できます。
- カスタムレジリエンススコアでは、障害モード評価とレジリエンステストのシグナルを組み合わせ、組織に合わせたスコアを作成できます。
- AWS Lambdaの依存関係検出は、VPC接続の有無にかかわらず、関数が実際に使用する依存関係を表示いたします。
- 本アップデートは、プラットフォームエンジニアリングチームおよびサイト信頼性チームに適しております。
- 中央チームはAWS Organizations経由でテンプレートを共有でき、アプリケーションチームは共通基準でテストできます。

---

## まとめ

- AWS Resilience Hub adds three new capabilities について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-resilience-hub-adds-three-new-capabilities/)

### 関連情報

- [Document history for the AWS Resilience Hub User Guide](https://alb.prod.www.docs.aws.a2z.com/resilience-hub/latest/userguide/doc-history.html)
- [[レポート] AWS Resilience Hub によるレジリエンスの運用化 #AWSreInvent #COP367](https://dev.classmethod.jp/articles/reinvent2026-report-cop367)
- [Available tests - AWS Resilience Hub](https://docs.aws.amazon.com/resilience-hub/latest/userguide/next-gen-resilience-testing-available-tests.html)
- [Recommended resilience testing in the next generation of AWS Resilience Hub](https://aws-news.com/article/2026-10-26-recommended-resilience-testing-in-the-next-generation-of-aws-resilience-hub)
- [The new AWS Resilience Hub found a Failure Mode missed for two years](https://www.javierinthecloud.com/p/328aef02-4f95-44f2-aacd-d7e296a175cb)