---
title: Campaign v8 リリースノート
description: Campaign v8 最新リリース
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0e565f6ff87e1b345e6a171422fb18a47814c31d
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# 最新リリース {#latest-release}

このページには、Campaign v8（コンソール）**最新リリース**&#x200B;の新機能、改善点およびバグ修正が記載されています。 Campaign のリリース、バージョン、アップグレードについて詳しくは、[このページ](upgrades.md)を参照してください。 その他のリリースは、このドキュメントの以前のリリースの節に記載されています。

## リリース 8.10.1 {#release-8-10-1}

>[!NOTE]
>
>リリース 8.10.1は、Limited Availability （LA）リリースです。

_2026年11月26日_

### 機能 {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **リンクされたスキーマ読み取りフィルタリング**: スキーマレベルの読み取り制限は、ワークフロークエリやエンリッチメントなど、リンクされたスキーマを通じてアクセスされるデータにも適用されるようになりました。 以前は、これらのフィルターは、保護されたスキーマがメインのクエリディメンションであった場合にのみ適用されていました。 この機能はデフォルトで無効になっています。 インスタンスで有効にするには、値1で&#x200B;**FeatureFlag_XtkQuery_ApplySysFilterOnLinks** オプションを作成します。 （NEO-86385）

### 改善点 {#improvements-8-10-1}

* Amazon S3 アップロードのメモリ使用量が削減されました。 マルチパートアップロードデータは、メモリにバッファリングされるのではなく、ディスクから直接ストリーミングされるようになり、書き出されたファイルのサイズに合わせてメモリ使用量が増加するのを防ぐことができます。 （NEO-96666）
* キャンペーン実行が改善されました。 既に開始されている継続的な配信、再試行、一時停止、またはキャンセルされた配信は、実行中のジョブとしてカウントされなくなり、キャンペーン実行の不要な遅延を回避できます。 （NEO-98699）

### 修正点 {#fixes-8-10-1}

* 10進数のHTML文字参照を含むリンクのホットクリックレポートでオーバーレイが見つからない問題を修正しました。 実際のクリックの追跡とカウントには影響がありませんでした。 （NEO-95898）
