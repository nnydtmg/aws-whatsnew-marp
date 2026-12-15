# AWS Network Firewall が Agentic Offensive Frameworks を検知

AWS Network Firewall now detects Agentic Offensive Frameworks

**カテゴリ:** What's New
**公開日:** 2026-12-14T18:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks)

このページでは、AWS What's Newで発表された「AWS Network Firewall now detects Agentic Offensive Frameworks」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Network Firewallがエージェント型攻撃フレームワーク（Agentic Offensive Frameworks）を自動的に検知・ブロックするようになりました。既にアクティブ脅威防御マネージドルールグループをご利用のお客様は、追加作業なしでセキュリティが強化されます。

## このアップデートで何が変わったか

AWS Network Firewallのアクティブ脅威防御マネージドルールグループ（Active threat defense managed rule groups）に、複数のAgentic Offensive Frameworks（AOFs）の侵害指標（IoCs）が含まれました。対象フレームワークはARTEX、Cairn、CyberStrike、CyberStrike AI、HexStrike、PentAGI、RedAmon、RedCell、ScopeWeaver、Strix、Xalgorixなどです。AWSがIoCを自動追加するため、お客様がルールを更新する必要はありません。既に当該ルールグループをご利用の場合、関連インフラストラクチャとのトラフィックがブロックされます。脅威アクターはAOFを使用して、偵察、脆弱性の特定、攻撃の実行をより速く大規模に自動化しています。Active threat defense managed rule groupsはNetwork Firewallポリシーでデフォルト有効であり、Automated Internet Firewallモードの推奨

## 対象ユーザー

AWS Network Firewallのアクティブ脅威防御マネージドルールグループ（Active threat defense managed rule groups）に、複数のAgentic Offensive Frameworks（AOFs）の侵害指標（IoCs）が含まれました。対象フレームワークはARTEX、Cairn、CyberStrike、CyberStrike AI、HexStrike、PentAGI、RedAmon、RedCell、ScopeWeaver、Strix、Xalgorixなどです。AWSがIoCを自動追加するため、お客様がルールを更新する必要はありません。既に当該ル

## 詳細

AWS Network Firewallのアクティブ脅威防御マネージドルールグループ（Active threat defense managed rule groups）に、複数のAgentic Offensive Frameworks（AOFs）の侵害指標（IoCs）が含まれました。対象フレームワークはARTEX、Cairn、CyberStrike、CyberStrike AI、HexStrike、PentAGI、RedAmon、RedCell、ScopeWeaver、Strix、Xalgorixなどです。AWSがIoCを自動追加するため、お客様がルールを更新する必要はありません。既に当該ルールグループをご利用の場合、関連インフラストラクチャとのトラフィックがブロックされます。脅威アクターはAOFを使用して、偵察、脆弱性の特定、攻撃の実行をより速く大規模に自動化しています。Active threat defense managed rule groupsはNetwork Firewallポリシーでデフォルト有効であり、Automated Internet Firewallモードの推奨ポリシーに含まれます。セキュリティチームは独自ルールの調査や維持をせずに、エージェント型脅威へ即座に対応できます。本機能はAWS Network Firewallが利用可能なすべてのリージョン（AWS GovCloud (US)および中国リージョンを含む）でサポートされます。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks)