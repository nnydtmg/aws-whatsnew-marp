---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon VPCが個別セキュリティグループのカスタムルール制限をサポート

Amazon VPC now supports custom rule limits for individual security groups

**What's New** | 2026\-12\-21T23:31:00

---

## 概要

- Amazon VPCでは、個々のセキュリティグループにカスタムルール制限を設定できるようになり、必要なルール数に応じて柔軟に構成できます。
- 本機能は、アカウントレベルの制限に制約されていたお客様に適しています。

---

## 前提・背景

### 関連する最近の動向

- **AWS Security Groups: Rules, Limits, and Best Practices**
  Key takeaways Avoid the Default Group: The default security group in a VPC has overly permissive rul...
  [詳細](https://www.binadox.com/blog/aws-security-groups-best-practices)

- **Security Groups vs NACLs – Key Differences &amp; Exam Cheat Sheet**
  AWS VPC Security Group vs NACLs Security Groups Acts at an Instance lev...

---

## 変更内容・新機能

-新機能は、個々のセキュリティグループに対するカスタムルール制限です。
-セキュリティグループごとにインバウンドまたはアウトバウンドルールの最大数を設定できます。
-各セキュリティグループを必要なルール数に合わせてサイズ設定し、ネットワークインターフェースに最大16個までアタッチできます。
-制限は作成時または後からAWS CLIやAWS SDKで変更できます。
-本アップデートは、一部のセキュリティグループでより多くのルールを必要とするお客様に適しています。

---

## まとめ

- Amazon VPC now supports custom rule limits for individual security groups について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/custom-rule-limits/)

### 関連情報

- [AWS Security Groups: Rules, Limits, and Best Practices](https://www.binadox.com/blog/aws-security-groups-best-practices)
- [Security Groups vs NACLs – Key Differences &amp; Exam Cheat Sheet](https://jayendrapatil.com/aws-vpc-security-group-vs-nacls)
- [VPC limits: VPCs, subnets, security group rules, Elastic IPs](https://cloudconsole.dev/limits/vpc-limits)
- [Security group rules best practices for AWS VPCs](https://cloudconsole.dev/config/security-group-rules)
- [Comparing Security Groups vs Network ACLs for Layered VPC Traffic Filtering \| AWS re:Post](https://repost.aws/articles/ARQZNzTNMrS1KOE99ITug6_w/comparing-security-groups-vs-network-acls-for-layered-vpc-traffic-filtering)