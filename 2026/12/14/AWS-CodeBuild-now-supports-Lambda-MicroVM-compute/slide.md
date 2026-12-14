---
marp: true
theme: aws-whatsnew
paginate: true
---

# AWS CodeBuildがLambda MicroVMコンピュートをサポート

AWS CodeBuild now supports Lambda MicroVM compute

**What's New** | 2026-12-14T16:10:00

---

## 概要

- AWS CodeBuildがLambda MicroVMコンピュートを新たにサポートし、コンテナ化されたアプリケーションのビルドに高速起動と高い隔離性を提供いたします。
- 既存のbuildspecファイルはそのままご利用いただけます。

---

## 前提・背景

### 関連する最近の動向

- **Lambda Now Comes in Three Shapes | AWS Builder Center**
  [詳細](https://builder.aws.com/content/3LmNG2STjfdIrh1BIvWkHHDZpsi/lambda-now-comes-in-three-shapes)

- **Lambda Now Comes in Three Shapes | AWS Builder Center**
  [詳細](https://builder.aws.com/content/3LmNG2STjfdIrh1BIvWkHHDZpsi/lambda-now-comes-in-three-shapes-event-functions-web-functions-and-micro-vms)

- **AWS adds x86 ...

---

## 変更内容・新機能

-新機能として、AWS CodeBuildがLambda MicroVMコンピュートをサポートするようになりました。
-お客様はLambda MicroVMを使用してソフトウェアパッケージのビルドとテストを行え、高速な起動時間、Dockerサポート、最大8時間のビルドタイムアウトをご利用いただけます。
-各ビルドは独自のMicroVMを取得し、高い隔離性を提供いたします。
-このアップデートは、コンテナ化されたアプリケーションを構築するチームに適しております。
-セルフホストランナーを使用するチームや、迅速な初期化の恩恵を受ける頻繁なビルドジョブを実行するチームにもおすすめいたします。

---

## まとめ

- AWS CodeBuild now supports Lambda MicroVM compute について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/codebuild-lambda-microvm-support/)

### 関連情報

- [Lambda Now Comes in Three Shapes | AWS Builder Center](https://builder.aws.com/content/3LmNG2STjfdIrh1BIvWkHHDZpsi/lambda-now-comes-in-three-shapes)
- [Lambda Now Comes in Three Shapes | AWS Builder Center](https://builder.aws.com/content/3LmNG2STjfdIrh1BIvWkHHDZpsi/lambda-now-comes-in-three-shapes-event-functions-web-functions-and-micro-vms)
- [AWS adds x86 to Lambda MicroVMs](https://puppyip.com/en/resources/aws-lambda-microvms-x86-architecture-region-guide)
- [AWS November 2026: The Biggest Updates!](https://builder.aws.com/content/3MnH6JmDpcA7UIdLT7oGUh2yhd0/aws-november-the-biggest-updates)
- [Introducing Lambda MicroVMs](https://dev.to/aws-builders/introducing-lambda-microvms-isolated-stateful-sandboxes-for-running-untrusted-code-on-aws-5chf)