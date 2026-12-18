---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS WAFが匿名化ソース向けの詳細なIPカテゴリラベルを導入

AWS WAF introduces granular IP category labels for anonymization sources

**What's New** | 2026\-12\-18T08:00:00

---

## 概要

- AWS WAFは匿名化ソースからのリクエストに詳細なIPカテゴリラベルを自動付与する新機能を導入いたしました。
- 本機能はカスタムルールで保護を細かく調整したいお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **Custom Rules \- AWS Security Services Best Practices**
  Custom Rules Common Rules for Most Deployments Rate\-based rules Rate\-based rule scoped to Anonymous...
  [詳細](https://aws.github.io/aws-security-services-best-practices/guides/waf/custom-rules/docs)

- **AWS WAF HostingProviderIPList: does it block AI crawlers? \| Crawlito**
  AWS WAF HostingProviderIPList: does it block...

---

## 変更内容・新機能

-新機能として、AWS WAFは匿名化ソースからのリクエストに住宅用プロキシ、オープンプロキシ、VPN、およびTorネットワークノードなどの詳細なIPカテゴリラベルを自動的に付与いたします。
- 匿名化ソースのプロバイダーが特定できる場合は、プロバイダー名のラベルも付与されます。
- 本ラベルはAnonymous IPリストマネージドルールグループと比較してより詳細であり、より幅広いIPアドレスをカバーいたします。
- マネージドルールグループを使用しなくてもラベルを取得でき、ラベル生成に追加料金はかかりません。
- 本アップデートは、カスタムルールでアプリケーションの保護を調整したいお客様に適しております。
- サインインやチェックアウトパスにおける住宅用プロキシのレート制限、VPNへのチャレンジ、機密エンドポイントからの匿名化トラフィックのブロックなどを行いたいお客様に有用です。

---

## まとめ

- AWS WAF introduces granular IP category labels for anonymization sources について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-ip-category-labels/)

### 関連情報

- [Custom Rules \- AWS Security Services Best Practices](https://aws.github.io/aws-security-services-best-practices/guides/waf/custom-rules/docs)
- [AWS WAF HostingProviderIPList: does it block AI crawlers? \| Crawlito](https://crawlito.com/blog/aws-waf-hosting-provider-ip-list-crawlers)
- [Do more with AWS WAF labels using dynamic label interpolation \| AWS Security Blog](https://aws.amazon.com/blogs/security/do-more-with-aws-waf-labels-using-dynamic-label-interpolation)
- [AWS WAF \| AWS Security Blog](https://aws.amazon.com/blogs/security/category/security-identity-compliance/aws-waf)