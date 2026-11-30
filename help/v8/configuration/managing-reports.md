---
product: campaign
title: レポートの管理
description: レポートの管理
feature: Reporting, Configuration
version: Campaign v8, Campaign Classic v7
role: Developer
exl-id: 68908664-3cf6-4a6c-a327-c7f059c27aa3
TQID: 'https://experienceleague.adobe.com/LA4v5oODC9n5K2Ttox9SF7lwcGQOU7IDEvL1P4Sls-4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: a7d19cbea494f72fbde74a2de74edd1598ed1a05
workflow-type: tm+mt
source-wordcount: '172'
ht-degree: 3%
---
# レポートの管理{#managing-reports}



デフォルトのAdobe Campaign受信者（nm:recipientまたはスキーマリンク）に固有のスキーマに基づくレポートは、カスタムテーブルのデータと、ターゲットマッピングを介してリンクされたテーブルのデータを考慮するために再開発する必要があります（[&#x200B; ターゲットマッピング &#x200B;](target-mapping.md)節を参照）。

新しいレポートを作成するには、[&#x200B; カスタムレポートを作成するための主な手順](../reporting/custom-reports.md)を参照してください。

場合によっては、これらのテーブルに固有の新しいキューブも配置する必要があります。 キューブの詳細については、[&#x200B; キューブの基本を学ぶ](../reporting/gs-cubes.md)を参照してください。

次のレポートが関係しています：

* **[!UICONTROL 最近の提案の追跡]** （recentPropositions）: リアルタイムの提案の追跡。
* **[!UICONTROL 開封数の内訳]** （opensByUserAgent）: ユーザーソフトウェアに応じて開封数が分類されます。
* **[!UICONTROL 共有アクティビティの統計]** （forwardActivities）：共有アクティビティ、開封数、サブスクリプション数を期間ごとに分析します。
* **[!UICONTROL トラッキング指標]** （mobileAppDeliveryFeedback）: モバイルアプリケーションでの配信のトラッキング指標。
* **[!UICONTROL オファー分析]** （offerAnalysis）：日付とチャネルごとのオファー分析。
* **[!UICONTROL 反応率]** （mobileAppDistribution）：最新の配信の反応率。
* **[!UICONTROL サブスクリプションの内訳]** （mobileAppDistribution）: モバイルアプリケーションごとのアクティブなサブスクリプションの内訳。
