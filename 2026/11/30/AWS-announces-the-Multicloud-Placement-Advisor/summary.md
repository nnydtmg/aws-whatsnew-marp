# AWSがMulticloud Placement Advisorを発表

AWS announces the Multicloud Placement Advisor

**カテゴリ:** What's New
**公開日:** 2026-11-29T08:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/multicloud-placement-advisor/)

このページでは、AWS What's Newで発表された「AWS announces the Multicloud Placement Advisor」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWSはMulticloud Placement Advisor（MPA）を発表しました。企業がクラウド間のワークロード配置を客観的に判断するためのオープンソースツールです。繰り返し可能で説明可能かつ定量的なアプローチで、各ワークロードの最適な配置先を決めることができます。

## このアップデートで何が変わったか

AWS today announced the Multicloud Placement Advisor (MPA), an open-source tool that gives enterprises a repeatable, explainable, and quantifiable approach to deciding where each workload belongs across their cloud service providers. Without an objective way to decide where a workload belongs, placement decisions default to inertia, vendor relationships, and organizational politics, resulting in unnecessary cost, operational gaps, resource duplication, and compliance exposure. MPA addresses five

## 対象ユーザー

AWS today announced the Multicloud Placement Advisor (MPA), an open-source tool that gives enterprises a repeatable, explainable, and quantifiable approach to deciding where each workload belongs across their cloud service providers. Without an objective way to decide where a workload belongs, place

## 詳細

AWS today announced the Multicloud Placement Advisor (MPA), an open-source tool that gives enterprises a repeatable, explainable, and quantifiable approach to deciding where each workload belongs across their cloud service providers. Without an objective way to decide where a workload belongs, placement decisions default to inertia, vendor relationships, and organizational politics, resulting in unnecessary cost, operational gaps, resource duplication, and compliance exposure. MPA addresses five specific decision risks: decision bias, lock-in and portability risk, financial exposure, concentration risk, and compliance and regulatory risk. The solution uses a three-layer framework where customers set their own priority weights across strategic drivers, answer questions describing their workload's technical portability and organizational capabilities and receive evidence-based scores computed using Multi-Attribute Utility Theory and validated with chi-square significance testing. An Amazon Bedrock AI model layer helps customers answer questions in sufficient detail, and all AI-based reasoning, inputs, and calculations are provided in a fully auditable fashion with an AI chat feature for simple Q&A. MPA is available now at https://github.com/awslabs/multicloud-workload-placement-advisor under an Apache 2.0 license. Enterprises can clone MPA to run assessments themselves or reach out to their AWS account teams to schedule a walkthrough with AWS multicloud experts. 新機能はマルチクラウド配置アドバイザー（MPA）というオープンソースツールです。ワークロードの配置先を決定する反復可能で説明可能かつ定量的なアプローチを提供します。5つの意思決定リスクに対応し、多属性効用理論とカイ二乗検定によるスコアを算出します。Amazon BedrockのAIが質問回答を支援し、監査可能な結果とAIチャットを提供します。Apache 2.0ライセンスでGitHubで公開されています。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/multicloud-placement-advisor/)