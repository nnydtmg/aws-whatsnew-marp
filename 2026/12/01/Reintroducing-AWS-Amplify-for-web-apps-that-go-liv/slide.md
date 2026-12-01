---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Amplifyが再登場、1分未満でWebアプリを公開可能に

Reintroducing AWS Amplify for web apps that go live in under a minute

**What's New** | 2026-11-30T08:00:00

---

## 概要

- AWS Amplifyはホスティング、PostgreSQL、認証、データAPIを一体提供し、1分未満でライブ公開できる新機能を追加しました。
- 本アップデートはAIコーディングエージェントで迅速にWebアプリを出荷したいビルダーに適しています。

---

## 前提・背景

### これまでの課題

AWS Amplifyがホスティング、PostgreSQLデータベース、認証、および自動生成されたデータAPIを1つのサービスで提供します。コードからライブURLまで1分未満で公開でき、Next.js、SvelteKit、Astroなどのフルサーバーサイドレンダリングに対応しています。1つの月額プランでホスティング、データベース、サインインをカバーし、シートごとの料金はありません。Kiro、Claude Code、Codex、CursorなどのAIコーディングエージェントを用いるビルダーに適して

---

### 関連する最近の動向

- **Reintroducing AWS Amplify for web apps that go live in under a minute - AWS**
  [詳細](https://aws.amazon.com/abo...

---

## 変更内容・新機能

AWS Amplifyがホスティング、PostgreSQLデータベース、認証、および自動生成されたデータAPIを1つのサービスで提供します。コードからライブURLまで1分未満で公開でき、Next.js、SvelteKit、Astroなどのフルサーバーサイドレンダリングに対応しています。1つの月額プランでホスティング、データベース、サインインをカバーし、シートごとの料金はありません。Kiro、Claude Code、Codex、CursorなどのAIコーディングエージェントを用いるビルダーに適しています。ホスティング、データベース、サインインを別プロバイダーから接続する手間を省き、迅速に本番へ出荷できます。既存のAmplifyアプリとバックエンドはコード変更なしで従来どおり動作します。フロントエンドとバックエンドの変更を一緒にデプロイし、新バージョン公開前にデータベース変更を適用します。プレビュー環境には独自のデータベースが付与され、本番データを保護します。同じコマンドでデプロイ、ログ確認、ロールバックが可能です。アプリはAWS上で動作し、トラフィックに応じてスケールし、コンプライアンス

---

## まとめ

- Reintroducing AWS Amplify for web apps that go live in under a minute について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/)

### 関連情報

- [Reintroducing AWS Amplify for web apps that go live in under a minute - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/)
- [Fullstack TypeScript: Reintroducing AWS Amplify | Front-End Web & Mobile](https://aws.amazon.com/blogs/mobile/amplify-gen2-ga)
- [AWS Amplify Developer Guide](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- [AWS Amplify pricing](https://aws.amazon.com/amplify/pricing/)
- [Agent Toolkit for AWS](https://aws.amazon.com/products/developer-tools/agent-toolkit-for-aws/#getting-started)