---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS Backupがオンプレミスと自己管理型ワークロードの保護を開始

AWS Backup now protects on-premises and self-managed workloads

**What's New** | 2026-11-29T08:00:00

---

## 概要

- AWS Backupはオンプレミスおよび自己管理型ワークロードの保護を開始しました。
- ハイブリッド環境のお客様は、既存のバックアップポリシー・ボールト・セキュリティコントロールを用いた統一されたバックアップ戦略をご利用いただけます。
- Cohesity技術の仮想バックアップアプライアンスにより、物理サーバー、NASファイル共有、VMware仮想マシン、OracleおよびMicrosoft SQL Serverを保護できます。

---

## 前提・背景

### 関連する最近の動向

- **AWS Backup now protects on-premises and self-managed workloads - AWS**
  [詳細](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-backup-on-premises-self-managed-workloads/)

- **Protect on-premises and self-managed workloads with AWS Backup**
  [詳細](https://aws.amazon.com/blogs/storage/protect-on-premises-and-self-managed-workloads-with-aws-backup/)

- **What AWS Backup Cohe...

---

## 変更内容・新機能

AWS BackupがCohesityデータ保護技術を活用し、オンプレミスリソースおよびAWS上の自己管理型ワークロードへの集中データ保護を拡張しました。保護対象はオンプレミスの物理サーバー、NASファイル共有、VMware仮想マシン、およびオンプレミスまたはAWS上の自己管理型Oracle / Microsoft SQL Serverです。Cohesity製の仮想バックアップアプライアンスをオンプレミスまたはAmazon VPCにデプロイし、ローカル・重複排除・データベースネイティブなバックアップで高速リカバリを実現します。リカバリポイントはAWS Backupの標準ボールトまたは論理的エアギャップボールトへコピーでき、イミュータブルな隔離ストレージでランサムウェア耐性をオンプレミスにも拡張できます。料金は従量課金でAWSがサポートし、コールドストレージで長期保管コストを低減できます。開始手順は、AWS BackupコンソールまたはCLIからアプライアンスをダウンロードして環境にデプロイし、保護対象リソースを登録してバックアッププランに割り当てるだけです。

---

## ユースケース

AWS BackupがCohesityデータ保護技術を活用し、オンプレミスリソースおよびAWS上の自己管理型ワークロードへの集中データ保護を拡張しました。保護対象はオンプレミスの物理サーバー、NASファイル共有、VMware仮想マシン、およびオンプレミスまたはAWS上の自己管理型Oracle / Microsoft SQL Serverです。Cohesity製の仮想バックアップアプライアンスをオンプレミスまたはAmazon VPCにデプロイし、ローカル・重複排除・データベースネイティブなバックアップで高速リカバリを実現します。リカバリポイントはAWS Backupの標準ボールトまたは論理的エア

---

## まとめ

- AWS Backup now protects on-premises and self-managed workloads について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-backup-on-premises-self-managed-workloads/)

### 関連情報

- [AWS Backup now protects on-premises and self-managed workloads - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-backup-on-premises-self-managed-workloads/)
- [Protect on-premises and self-managed workloads with AWS Backup](https://aws.amazon.com/blogs/storage/protect-on-premises-and-self-managed-workloads-with-aws-backup/)
- [What AWS Backup Cohesity Actually Does and When to Use It](https://hoop.dev/blog/what-aws-backup-cohesity-actually-does-and-when-to-use-it)
- [AWS Backup on-premises and self-managed workloads](https://aws.amazon.com/backup/features/on-premises-and-self-managed-workloads)
- [AWS Backup feature availability](https://docs.aws.amazon.com/aws-backup/latest/devguide/backup-feature-availability.html)