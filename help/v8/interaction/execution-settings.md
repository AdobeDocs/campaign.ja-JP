---
product: campaign
title: 実行設定
description: 実行設定
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: simulating-offers
exl-id: e2dea4a0-9ed8-47b6-a16b-eeee653d2290
TQID: 'https://experienceleague.adobe.com/k2-e-laXDXtVyBJnoiyKAdNHKiS3nB-t1X1cEaqeudM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '214'
ht-degree: 62%
---
# 実行設定{#execution-settings}

>[!BEGINSHADEBOX]

**このページでは：** Adobe Campaignのパフォーマンスを最適化し、発生する可能性のある誤動作を検出するために、優先度に基づいてシミュレーションをスケジュールし、ジャーナルにSQL クエリを記録する方法を説明します。

>[!ENDSHADEBOX]

シミュレーションを作成する際には、必要に応じて実行設定を指定できます。 これらの設定を使用すると、優先度に応じて負荷が小さい時間帯にシミュレーションを実行したり、SQL クエリをログに記録したりできます。 このステージはオプションです。

実行設定は、後でシミュレーションウィンドウの「**[!UICONTROL 一般]**」タブで変更できます。

![実行設定を含むシミュレーションの一般タブ：低いアクティビティのスケジュール設定、SQLのログ記録および優先度リスト。](assets/offer_simulation_008.png)

* **[!UICONTROL アクティビティが少ない時間の実行をスケジュール]**：選択した優先度（低、平均、高）に基づいてシミュレーションをスケジュールして、Adobe Campaignのパフォーマンスを最適化できます。
* **[!UICONTROL 優先順位]**：これは、スケジュールするシミュレーションに適用するレベルです。 「**[!UICONTROL 実行スケジュールを低アクティビティの時間に設定]**」オプションがオンになっている場合、アクティビティの少ない時間帯がキャンペーン開始時間として選択されます。
* **[!UICONTROL SQL クエリをログに記録]**：この機能は、エキスパートユーザー専用です。 この機能を使用すると、SQL クエリのログを表示するタブが追加され、シミュレーションがエラーで終了した場合に不具合を探すことができます。
