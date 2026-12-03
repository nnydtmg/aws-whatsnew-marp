---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Ops Agentのコード変更リスク分析が一般提供開始

AWS Ops Agent code change risk analysis is now generally available

**What's New** | 2026-12-02T16:00:00

---

## 概要

- AWS Ops Agentのコード変更リスク分析が一般提供され、デプロイ前に本番リスクを確認できるようになりました。
- 本機能は開発者およびDevOpsチームの皆様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **This Month in AWS DevOps Agent: November 2026 | AWS Cloud Operations Blog**
  [詳細](https://aws.amazon.com/blogs/mt/this-month-in-aws-devops-agent-november-2026)

- **What's new - AWS DevOps Agent**
  [詳細](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html)

- **Code Change Risk Analysis - AWS Ops Agent (formerly DevOps Agent)**
  [詳細](https://docs.aws.amazon...

---

## 変更内容・新機能

AWS Ops Agent（旧称 AWS DevOps Agent）のコード変更リスク分析（Code Change Risk Analysis）が一般提供開始となりました。本機能は、接続済みリポジトリと環境から学習した依存関係とアプリケーショントポロジーを用いて、デプロイ前に本番リスクをレビューします。分析はカスタムエージェント、チャット、Webhook、または自動プルリクエスト分析で依頼できます。オブザーバビリティメトリクスとアラーム、IAMやリソースポリシー、データフローの失敗を確認します。ブランチごとにレビュー深度を設定でき、静的コード分析と検証テストを選択できます。プレビュー顧客向けのリリース準備レビューはコード変更リスク分析に名称変更され、リリーステストは2026年12月2日以降利用できなくなります。AWS Ops Agentが利用可能なすべての商用AWSリージョンで提供され、2027年2月2日まで追加料金なしで利用できます。

---

## まとめ

- AWS Ops Agent code change risk analysis is now generally available について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/)

### 関連情報

- [This Month in AWS DevOps Agent: November 2026 | AWS Cloud Operations Blog](https://aws.amazon.com/blogs/mt/this-month-in-aws-devops-agent-november-2026)
- [What's new - AWS DevOps Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html)
- [Code Change Risk Analysis - AWS Ops Agent (formerly DevOps Agent)](https://docs.aws.amazon.com/zh_cn/devopsagent/latest/userguide/working-with-devops-agent-code-change-risk-analysis-index.html)
- [Code Change Risk Analysis - AWS DevOps Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/working-with-devops-agent-code-change-risk-analysis-index.html)
- [About AWS DevOps Agent - AWS DevOps Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/organization-association.html)