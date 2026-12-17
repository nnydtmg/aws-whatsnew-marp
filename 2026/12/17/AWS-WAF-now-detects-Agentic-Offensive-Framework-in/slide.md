---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS WAFがAgentic Offensive Frameworkのインフラを検出可能に

AWS WAF now detects Agentic Offensive Framework infrastructure

**What's New** | 2026\-12\-17T08:00:00

---

## 概要

- AWS WAFのIPレピュテーションリストがAOF関連インフラを検出・ブロックするよう更新され、お客様は追加操作なしでAIを活用した攻撃から保護できるようになりました。

---

## 前提・背景

### 関連する最近の動向

- **AWS WAF Security Automations: A Full Web ACL Template**
  AWS WAF Security Automations: a full web ACL template that retires in December 2026 Editorial analys...
  [詳細](https://hysenlabs.com/projects/aws-solutions-aws-waf-security-automations)

- **AWS Network Firewall now detects Agentic Offensive Frameworks \- AWS**
  AWS Network Firewall now detects Agentic Offensive Framewor...

---

## 変更内容・新機能

新機能は、AWS WAFのIPレピュテーションリストマネージドルールグループが、エージェント型攻撃フレームワーク（AOF）に関連するIPアドレスを検出することです。対象にはARTEX、Cairn、CyberStrike、CyberStrike AI、HexStrike、PentAGI、RedAmon、RedCell、ScopeWeaver、Strix、Xalgorixが含まれます。AWSManagedIPReputationListルールは、お客様の操作なしで当該インフラからのリクエストをブロックいたします。本更新は、WebアプリケーションおよびAPIをAIを活用した攻撃から保護したいAWS WAFのお客様に適しております。

---

## ユースケース

新機能は、AWS WAFのIPレピュテーションリストマネージドルールグループが、エージェント型攻撃フレームワーク（AOF）に関連するIPアドレスを検出することです。対象にはARTEX、Cairn、CyberStrike、CyberStrike AI、HexStrike、PentAGI、RedAmon、RedCell、ScopeWeaver、Strix、Xalgorixが含まれます。AWSManagedIPReputationListルールは、お客様の操作なしで当該インフラからのリクエストをブロックいたします。本更新は、WebアプリケーションおよびAPIをAIを活用した攻撃から保護したいAWS 

---

## まとめ

- AWS WAF now detects Agentic Offensive Framework infrastructure について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-detects-agentic-frameworks/)

### 関連情報

- [AWS WAF Security Automations: A Full Web ACL Template](https://hysenlabs.com/projects/aws-solutions-aws-waf-security-automations)
- [AWS Network Firewall now detects Agentic Offensive Frameworks \- AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks)
- [aws waf bot control explained · oss\-invisible/playwright Wiki · GitHub](https://github.com/oss-invisible/playwright/wiki/aws-waf-bot-control-explained)
- [AWS WAF Architecture &amp; Coverage Assessor \| AWS Builder Center](https://builder.aws.com/content/3JBfgxUaHJKoWo0MJHngduKaybh/aws-waf-architecture-coverage-assessor)
- [Back Issues/Search](https://itnews.myitnewsletter.com/article/189396)