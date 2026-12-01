---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Credential Daemonのプレビューを発表 — ホスト上の認証情報を安全に管理

AWS announces preview of AWS Credential Daemon for on-host credentials management

**What's New** | 2026-12-01T08:00:00

---

## 概要

- AWSは、認証情報をハードウェア保護キーで安全に管理するAWS Credential Daemonのプレビューを発表いたしました。
- 本アップデートは、ハイブリッドおよびマルチクラウド環境を運用するお客様や、ローカルツールおよびAIエージェントをご利用のお客様に適しております。

---

## 前提・背景

### 関連する最近の動向

- **credential-daemon/docs/overview.md at main · aws/credential-daemon · GitHub**
  [詳細](https://github.com/aws/credential-daemon/blob/main/docs/overview.md)

- **Credentials | Strands Agents**
  [詳細](https://strandsagents.com/docs/user-guide/box/credentials)

- **credential-daemon/docs/key-security.md at main · aws/credential-daemon · GitHub**
  [詳細](https://github.com/aws/credenti...

---

## 変更内容・新機能

- 新機能は、AWS Credential Daemon（credsd）のプレビューでございます。
- 本機能は、AWS認証情報とサードパーティのシークレットをハードウェア保護キーで安全に封印するオープンソースのローカル認証情報マネージャーでございます。
- AWS CLIは認証情報をデーモンに保存し、バックグラウンドでセッションを更新し、コード変更なしに一時認証情報を提供いたします。
- ディスク上の平文認証情報を排除し、最小権限の短命な認証情報とローカル監査ログを提供いたします。
- 手動の認証情報ローテーションが不要となり、運用の複雑さを軽減いたします。
- macOSおよびLinuxでプレビューとしてご利用いただけます。
- 本アップデートは、ハイブリッドおよびマルチクラウド環境を運用するお客様に適しております。
- ローカルツールやAIエージェントをご利用のお客様、ならびにセキュリティ体制の向上を求めるお客様に有用でございます。

---

## 効果・メリット

- - 新機能は、AWS Credential Daemon（credsd）のプレビューでございます。
- - 本機能は、AWS認証情報とサードパーティのシークレットをハードウェア保護キーで安全に封印するオープンソースのローカル認証情報マネージャーでございます。
- - AWS CLIは認証情報をデーモンに保存し、バックグラウンドでセッションを更新し、コード変更なしに一時認証情報を提供いたします。

---

## まとめ

- AWS announces preview of AWS Credential Daemon for on-host credentials management について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/)

### 関連情報

- [credential-daemon/docs/overview.md at main · aws/credential-daemon · GitHub](https://github.com/aws/credential-daemon/blob/main/docs/overview.md)
- [Credentials | Strands Agents](https://strandsagents.com/docs/user-guide/box/credentials)
- [credential-daemon/docs/key-security.md at main · aws/credential-daemon · GitHub](https://github.com/aws/credential-daemon/blob/main/docs/key-security.md)
- [Installing AWS Credential Daemon - AWS Command Line Interface](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-credsd-install.html)
- [credential-daemon/docs/reference/commands.md at main · aws/credential-daemon · GitHub](https://github.com/aws/credential-daemon/blob/main/docs/reference/commands.md)