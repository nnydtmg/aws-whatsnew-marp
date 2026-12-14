# AWS CodeBuildでLambda MicroVMコンピュートが利用可能に

AWS CodeBuild now supports Lambda MicroVM compute

**カテゴリ:** What's New
**公開日:** 2026-12-14T16:10:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/codebuild-lambda-microvm-support/)

このページでは、AWS What's Newで発表された「AWS CodeBuild now supports Lambda MicroVM compute」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

AWS CodeBuildがLambda MicroVMコンピュートを新たにサポートし、コンテナ化されたアプリケーションのビルドに高速起動と高い隔離性を提供いたします。既存のbuildspecファイルはそのままご利用いただけます。

## このアップデートで何が変わったか

-新機能として、AWS CodeBuildがLambda MicroVMコンピュートをサポートするようになりました。
-お客様はLambda MicroVMを使用してソフトウェアパッケージのビルドとテストを行え、高速な起動時間、Dockerサポート、最大8時間のビルドタイムアウトをご利用いただけます。
-各ビルドは独自のMicroVMを取得し、高い隔離性を提供いたします。
-Lambda MicroVMコンピュート構成は最夨32GBメモリ、16 vCPU、128GBディスクを提供します。
-課金はベースリソースに対する秒単位課金に加え、追加で割り当てたリソース分のみ課金されます。
-既存のbuildspecファイルはそのまま利用可能です。
-このアップデートは、コンテナ化されたアプリケーションを構築するチームに適しております。
-セルフホストランナーを使用するチームや、迅速な初期化の恩恵を受ける頻繁なビルドジョブを実行するチームにもおすすめです。
-利用可能リージョン: US East (Ohio, N. Virginia), US West (N. California, Orego

## 対象ユーザー

-新機能として、AWS CodeBuildがLambda MicroVMコンピュートをサポートするようになりました。
-お客様はLambda MicroVMを使用してソフトウェアパッケージのビルドとテストを行え、高速な起動時間、Dockerサポート、最大8時間のビルドタイムアウトをご利用いただけます。
-各ビルドは独自のMicroVMを取得し、高い隔離性を提供いたします。
-Lambda MicroVMコンピュート構成は最夨32GBメモリ、16 vCPU、128GBディスクを提供します。
-課金はベースリソースに対する秒単位課金に加え、追加で割り当てたリソース分のみ課金されます。
-既存のbu

## 詳細

-新機能として、AWS CodeBuildがLambda MicroVMコンピュートをサポートするようになりました。
-お客様はLambda MicroVMを使用してソフトウェアパッケージのビルドとテストを行え、高速な起動時間、Dockerサポート、最大8時間のビルドタイムアウトをご利用いただけます。
-各ビルドは独自のMicroVMを取得し、高い隔離性を提供いたします。
-Lambda MicroVMコンピュート構成は最夨32GBメモリ、16 vCPU、128GBディスクを提供します。
-課金はベースリソースに対する秒単位課金に加え、追加で割り当てたリソース分のみ課金されます。
-既存のbuildspecファイルはそのまま利用可能です。
-このアップデートは、コンテナ化されたアプリケーションを構築するチームに適しております。
-セルフホストランナーを使用するチームや、迅速な初期化の恩恵を受ける頻繁なビルドジョブを実行するチームにもおすすめです。
-利用可能リージョン: US East (Ohio, N. Virginia), US West (N. California, Oregon), Canada (Central), South America (Sao Paulo), Europe (Frankfurt, Ireland, London, Paris, Stockholm, Spain), Asia Pacific (Hong Kong, Tokyo, Seoul, Osaka, Singapore, Sydney, Malaysia, Thailand, Mumbai)

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/codebuild-lambda-microvm-support/)