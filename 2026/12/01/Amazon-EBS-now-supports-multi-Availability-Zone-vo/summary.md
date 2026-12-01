# Amazon EBSがマルチアベイラビリティーゾーンボリュームをサポート

Amazon EBS now supports multi-Availability Zone volumes

**カテゴリ:** What's New
**公開日:** 2026-11-30T16:45:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes)

このページでは、AWS What's Newで発表された「Amazon EBS now supports multi-Availability Zone volumes」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon EBSはマルチアベイラビリティーゾーンボリュームを新たにサポートするようになりました。この機能はビジネスクリティカルなワークロードの耐障害性を向上させたいお客様に適しております。データは2つの独立したアベイラビリティーゾーンに同期的に書き込まれ、gp3およびio2では計画的なダウンタイムや予期しないイベント時にもデータが利用可能です。

## このアップデートで何が変わったか

Amazon EBS now supports multi-Availability Zone volumes for increased resilience within a Region. EBS has always replicated your data within a single-Availability Zone (AZ) and now with multi-AZ volumes your data is synchronously written across two independent Availability Zones, increasing availability and durability. For gp3 and io2, your data stays available through planned application downtime and unexpected events without you having to build and manage your own cross-AZ replication. You can

## 対象ユーザー

Amazon EBS now supports multi-Availability Zone volumes for increased resilience within a Region. EBS has always replicated your data within a single-Availability Zone (AZ) and now with multi-AZ volumes your data is synchronously written across two independent Availability Zones, increasing availabi

## 詳細

Amazon EBS now supports multi-Availability Zone volumes for increased resilience within a Region. EBS has always replicated your data within a single-Availability Zone (AZ) and now with multi-AZ volumes your data is synchronously written across two independent Availability Zones, increasing availability and durability. For gp3 and io2, your data stays available through planned application downtime and unexpected events without you having to build and manage your own cross-AZ replication. You can now keep the data for your business-critical workloads in sync across two AZs. With multi-AZ volumes, you choose a standby AZ and EBS synchronously replicates your data to it. You keep using the EBS APIs you already know, and you initiate failover with a single API call when you are ready. You now have a recovery point objective of zero and 10-nines (99.99999999%) of durability for io2 volumes and 6-nines (99.9999%) of durability for gp3. EBS multi-AZ volumes are available in the majority of AWS regions. - データは2つの独立したアベイラビリティーゾーンに同期的に書き込まれます。 - gp3およびio2では計画的なダウンタイムや予期しないイベント時にもデータが利用可能です。 - スタンバイAZを選択し既存のEBS APIで単一のAPI呼び出しによりフェイルオーバーを開始できます。 - リカバリポイント目標はゼロでio2は10ナインgp3は6ナインの耐久性を提供いたします。 - このアップデートはビジネスクリティカルなワークロードのデータを2つのAZで同期させたいお客様に適しております。 - 独自のクロスAZレプリケーションを構築したくないお客様にとって有益です。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes)