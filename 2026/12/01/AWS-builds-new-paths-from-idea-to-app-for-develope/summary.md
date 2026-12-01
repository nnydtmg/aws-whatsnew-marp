# AWS Amplifyが1分未満でアプリ公開、Kiro Crew for Teamsも発表

AWS builds new paths from idea to app for developers

**カテゴリ:** AWS Blog
**公開日:** 2026-12-01T03:30:48
**元記事:** [元記事](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)

このページでは、AWS What's Newで発表された「AWS builds new paths from idea to app for developers」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

本日re:Invent 2026で発表された新しいAWS Amplifyは、コードからライブURLまで1分未満でウェブアプリをデプロイできる機能です。マネージドホスティング、データベース、認証を一箇所にまとめ、AWSを先に学ばなくても公開できます。あわせて発表された共有Kiro Crew for Teamsは、チームの継続作業と新機能開発を共有エージェントに任せられます。アイデアをすぐにアプリにしたい開発者およびコーディングエージェントが構築に集中できるようになります。

## このアップデートで何が変わったか

re:Invent 2026のキーノートで、AWSは開発者がアイデアからアプリまで素早く到達できる新しいパスを発表しました。

【共有Kiro Crew for Teams】
- チームの継続作業（バグ報告対応、コードレビュー等）と新機能開発を共有エージェントクルーに委譲
- チームのフィードバックをスキルに変換し、誰でも確認・改善可能
- Kiro memoriesがクライアント・デバイス間で引き継がれる

## 対象ユーザー

re:Invent 2026のキーノートで、AWSは開発者がアイデアからアプリまで素早く到達できる新しいパスを発表しました。

## 活用シーン

【ユースケース】
- アイデアをすぐにアプリ化したい開発者・コーディングエージェント
- 初めてAWSを利用する学生
- 設定に時間をかけたくない開発者
- チームで継続的な作業をエージェントに委譲したい組織

## 詳細

re:Invent 2026のキーノートで、AWSは開発者がアイデアからアプリまで素早く到達できる新しいパスを発表しました。

【新AWS Amplify】
- コードからライブURLまで1分未満でウェブアプリをデプロイ
- `aws amplifygen3 deploy` またはGitプッシュでデプロイ可能
- 15以上のフレームワークを認識し、必要なパーミッションを自動設定
- マネージドホスティング、データベース、認証を一箇所に集約
- 全アプリにpreviewとproduction環境が自動分離
- 1ステップで前回デプロイへのロールバックが可能
- `aws amplifygen3 local init --type fullstack` でデータベースと認証を初期化
- `aws amplifygen3 local run` でローカル開発が可能
- バックエンドはPostgreSQL、Better Auth、PostgRESTを利用したサーバーレス
- トラフィックがないときはスリープし、次のリクエストで数秒で起動
- Basicプランは$0/月（期限なし）、定額プランは$20/月から、キャップ設定可能
- エージェント向けにAPIが自己説明し、Amplify skillで再試行を削減

【共有Kiro Crew for Teams】
- チームの継続作業（バグ報告対応、コードレビュー等）と新機能開発を共有エージェントクルーに委譲
- チームのフィードバックをスキルに変換し、誰でも確認・改善可能
- Kiro memoriesがクライアント・デバイス間で引き継がれる

【2026年の関連発表】
- GitHub/Google/Apple/Amazonアカウントでサインアップ可能
- プロジェクト単位の支出上限（$20/月から）
- IAM Role Managerがデフォルト有効
- 1リージョンで開始する設計
- Agent Toolkit for AWSでエージェントにAWSスキルとガードレールを提供
- エージェンティックアカウント作成（エージェントがサインアップを開き短期証明情報を受け取る）
- Kiro Web、Kiro for iOS/Android、Kiro Crew、Kiro bots
- Strands harness（オープンソースエージェント、トークンコスト28%削減）
- Strands Box（OS雑離とポリシーでエージェントを安全に実行）
- AWS Continuum for code vulnerabilities
- AWS Emulator（ローカルでAWSをエミュレート）
- AWS Lambda Web Functions（Express/Next.jsをそのままデプロイ、最大128リクエスト並列）

【ユースケース】
- アイデアをすぐにアプリ化したい開発者・コーディングエージェント
- 初めてAWSを利用する学生
- 設定に時間をかけたくない開発者
- チームで継続的な作業をエージェントに委譲したい組織

## 参考リンク

- [元記事](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)