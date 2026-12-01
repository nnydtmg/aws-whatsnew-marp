# AWS Continuum for software supply chain がプレビュー提供開始

Introducing AWS Continuum for software supply chain (Preview)

**カテゴリ:** What's New
**公開日:** 2026-12-01T16:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/)

このページでは、AWS What's Newで発表された「Introducing AWS Continuum for software supply chain (Preview)」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS Continuum for software supply chainのプレビューにより、開発者とAIエージェントをサプライチェーン攻撃から保護いたします。オープンソースを安心してご利用いただけます。

## このアップデートで何が変わったか

AWS Continuum for software supply chainのプレビューが発表されました。本機能はオープンソースパッケージとMCPサーバーをインストール前に検査し、悪意のあるものをブロックいたします。行動検出エンジンによりブロックリストが最新に保たれます。Python、Node.js、Java、Go向けのセキュアなコンテナランタイムイメージも提供されます。本アップデートはオープンソースを迅速に採用する開発者およびAIコーディングエージェントに適しております。各パッケージを手作業で検証することが難しいチームにとって有益です。

公式発表の要点:
- AWS Continuum の新機能として、開発者とAIエージェントをサプライチェーン攻撃から保護
- ブロッキング機能はパブリックプレビュー。インストール前にOSSパッケージとMCPサーバーを検査し、悪意のあるものをブロック
- 行動検出エンジンがブロックリストを自動更新。手作業でのパッケージ検証が不要に
- Amazon Inspector は OpenSSF Malicious Packages データベースに195,

## 対象ユーザー

AWS Continuum for software supply chainのプレビューが発表されました。本機能はオープンソースパッケージとMCPサーバーをインストール前に検査し、悪意のあるものをブロックいたします。行動検出エンジンによりブロックリストが最新に保たれます。Python、Node.js、Java、Go向けのセキュアなコンテナランタイムイメージも提供されます。本アップデートはオープンソースを迅速に採用する開発者およびAIコーディングエージェントに適しております。各パッケージを手作業で検証することが難しいチームにとって有益です。

## 詳細

AWS Continuum for software supply chainのプレビューが発表されました。本機能はオープンソースパッケージとMCPサーバーをインストール前に検査し、悪意のあるものをブロックいたします。行動検出エンジンによりブロックリストが最新に保たれます。Python、Node.js、Java、Go向けのセキュアなコンテナランタイムイメージも提供されます。本アップデートはオープンソースを迅速に採用する開発者およびAIコーディングエージェントに適しております。各パッケージを手作業で検証することが難しいチームにとって有益です。

公式発表の要点:
- AWS Continuum の新機能として、開発者とAIエージェントをサプライチェーン攻撃から保護
- ブロッキング機能はパブリックプレビュー。インストール前にOSSパッケージとMCPサーバーを検査し、悪意のあるものをブロック
- 行動検出エンジンがブロックリストを自動更新。手作業でのパッケージ検証が不要に
- Amazon Inspector は OpenSSF Malicious Packages データベースに195,000件以上の悪意あるパッケージ報告を貢献（全体の80%以上、2026年11月13日時点）
- 開発者ワークステーション、ビルドパイプライン、AIコーディングエージェントに接続可能
- セキュアバイデザインのコンテナランタイムイメージをゲート付きプレビューで提供。Python、Node.js、Java、Go向け。Amazon Linux 2027ベースで必要最小限の構成、重大・高深刻度の脆弱性をパッチ済み
- ブロッキングは米国東部（バージニア北部）、米国西部（オレゴン）、欧州（フランクフルト）でパブリックプレビュー。パッケージ評価単位の料金
- AWS Management Console から有効化可能
- AWS re:Invent 2026 で発表。Continuum for threats、Continuum for agents も同時にプレビュー
- 悪意のあるOSSパッケージ、エージェントスキル、MCPサーバーをコードやAIエージェントに組み込む前にブロック
- 未パッチの脆弱性を含むバージョンや、脅威アクターに積極的に悪用されているパッケージの制限も可能

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/)