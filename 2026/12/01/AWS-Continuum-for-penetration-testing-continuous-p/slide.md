---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Continuumの継続的ペネトレーションテストと脅威モデリングが一般提供開始

AWS Continuum for penetration testing: continuous penetration testing and threat modeling now generally available

**What's New** | 2026-12-01T08:00:00

---

## 概要

- AWS Continuum for penetration testingにおいて、継続的なペネトレーションテストと脅威モデリングが一般提供となりました。
- この更新は、開発ライフサイクルの早い段階でセキュリティ問題を特定したいチームに適しております。
- 既にAWS Security Agentとして知られていた本サービスで、プレビューで提供されていた継続的ペネトレーションテストと脅威モデリングがGAとなり、新しいコンソール体験も追加されました。

---

## 前提・背景

### これまでの課題

AWS Continuum for penetration testing（既AWS Security Agent）は、継続的ペネトレーションテストと脅威モデリングを一般提供として提供するようになりました。両機能ともこれまではプレビューでした。新しいコンソール体験がAWS Continuumコンソールで利用可能になり、Continuum for code vulnerabilitiesなどの他機能と並んで提供されます。継続的ペネトレーションテスト機能は、CI/CDパイプラインからデプロイ時に自動

---

### 関連する最近の動向

- **AWS Continuum [What It Changes] | US Tech Automations**
  [詳細](https://ustechautomations.com/resources/blog/aws...

---

## 変更内容・新機能

AWS Continuum for penetration testing（既AWS Security Agent）は、継続的ペネトレーションテストと脅威モデリングを一般提供として提供するようになりました。両機能ともこれまではプレビューでした。新しいコンソール体験がAWS Continuumコンソールで利用可能になり、Continuum for code vulnerabilitiesなどの他機能と並んで提供されます。継続的ペネトレーションテスト機能は、CI/CDパイプラインからデプロイ時に自動テストを実行し、パイプライン出力に修正ガイダンス付きの検知結果を表示します。脅威モデリング機能は、STRIDEフレームワークを使用して設計文書やアプリケーションのソースコードを分析し、開発早期にセキュリティリスクを特定します。これらの機能はContinuum for penetration testingが提供される15のAWSリージョンで利用可能です。新しいコンソール体験は米国東部（バージニア北部）と米国西部（オレゴン）で利用できます。価格はContinuum for penetration 

---

## まとめ

- AWS Continuum for penetration testing: continuous penetration testing and threat modeling now generally available について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-continuous-pentest-ga/)

### 関連情報

- [AWS Continuum [What It Changes] | US Tech Automations](https://ustechautomations.com/resources/blog/aws-continuum-explained-what-it-changes)
- [What Is AWS Continuum? Pricing for Code Vulnerabilities and Penetration Testing](https://www.logeshwaran.org/2026/10/what-is-aws-continuum-pricing.html)
- [Security at Machine Speed: How AWS Continuum Finds, Validates, and Fixes Vulnerabilities](https://builder.aws.com/content/3FSBeB7JZdgaTXGKUwEbTk1zjso/security-at-machine-speed-how-aws-continuum-finds-validates-and-fixes-vulnerabilities-before-you-know-they-exist)
- [AWS Security Agent (Now Continuum) Pricing vs a Pentest](https://www.stingrai.io/blog/does-aws-security-agent-replace-cloud-penetration-test)