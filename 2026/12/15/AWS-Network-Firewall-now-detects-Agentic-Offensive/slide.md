---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Network Firewall が Agentic Offensive Frameworks を検知

AWS Network Firewall now detects Agentic Offensive Frameworks

**What's New** | 2026-12-14T18:00:00

---

## 概要

- AWS Network Firewallがエージェント型攻撃フレームワーク（Agentic Offensive Frameworks）を自動的に検知・ブロックするようになりました。
- 既にアクティブ脅威防御マネージドルールグループをご利用のお客様は、追加作業なしでセキュリティが強化されます。

---

## 前提・背景

### 関連する最近の動向

- **ARTEX Agentic Offensive Framework: Detection and Defense - Phoenix Security**
  [詳細](https://phoenix.security/artex-agentic-offensive-frameworks-machine-speed-intrusions)

- **AntiFox in the Wild: Forkable Agentic Frameworks Reach AWS Secrets**
  [詳細](https://labs.cloudsecurityalliance.org/research/csa-research-note-antifox-agentic-cloud-intrusions-20261112)

- **AWS Network, Ap...

---

## 変更内容・新機能

AWS Network Firewallのアクティブ脅威防御マネージドルールグループ（Active threat defense managed rule groups）に、複数のAgentic Offensive Frameworks（AOFs）の侵害指標（IoCs）が含まれました。対象フレームワークはARTEX、Cairn、CyberStrike、CyberStrike AI、HexStrike、PentAGI、RedAmon、RedCell、ScopeWeaver、Strix、Xalgorixなどです。AWSがIoCを自動追加するため、お客様がルールを更新する必要はありません。既に当該ルールグループをご利用の場合、関連インフラストラクチャとのトラフィックがブロックされます。脅威アクターはAOFを使用して、偵察、脆弱性の特定、攻撃の実行をより速く大規模に自動化しています。Active threat defense managed rule groupsはNetwork Firewallポリシーでデフォルト有効であり、Automated Internet Firewallモードの推奨

---

## まとめ

- AWS Network Firewall now detects Agentic Offensive Frameworks について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks)

### 関連情報

- [ARTEX Agentic Offensive Framework: Detection and Defense - Phoenix Security](https://phoenix.security/artex-agentic-offensive-frameworks-machine-speed-intrusions)
- [AntiFox in the Wild: Forkable Agentic Frameworks Reach AWS Secrets](https://labs.cloudsecurityalliance.org/research/csa-research-note-antifox-agentic-cloud-intrusions-20261112)
- [AWS Network, Application & AI Security: 2026 Innovations Ahead of re:Invent](https://www.linkedin.com/pulse/aws-network-application-ai-security-2026-innovations-ahead-muhammad-tk4fc)
- [Guidance for Agentic Network Firewall Automation on AWS](https://docs.aws.amazon.com/solutions/agentic-network-firewall-automation-on-aws)