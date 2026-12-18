---
product: campaign
title: 配信の設定
description: 専用のユースケースを通じて A/B テストを実行する方法を学ぶ
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
exl-id: 809de30b-7d08-40de-bf3e-dc80d62eae80
TQID: 'https://experienceleague.adobe.com/7fr4R6dly8-CJh9XYRpAwus1-AUJaz496LOPrWebt0k'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 85%
---
# A/B テスト：ワークフローでの配信の設定 {#step-4--configuring-the-deliveries-in-the-workflow}

>[!BEGINSHADEBOX]

**このページでは：**&#x200B;分割アクティビティを母集団AおよびBのメール配信にリンクする方法、テンプレートを選択し、配信AおよびBの結果を確認できるように5日間の待機アクティビティを設定する方法について説明します。

>[!ENDSHADEBOX]

[母集団が作成されたら](a-b-testing-uc-population-samples.md)、配信を設定できます。 このユースケースでは、最初の 2 つの配信によって、母集団 A と母集団 B に異なるコンテンツを送信できます。3 番目の配信はフォールバック配信です。A にも B にも属さない受信者に送信されます。そのコンテンツはスクリプトで計算され、開封率が最も高い受信者に応じて A または B のいずれかと同じになります。 3 番目の配信の待機期間を設定し、配信 A、配信 B の結果を特定する必要があります。そのため、3 番目の配信には「**[!UICONTROL 待機]**」アクティビティを実装します。

1. 「**[!UICONTROL 分割]**」アクティビティに移動し、母集団 A 用のトランジションを、既にワークフローにあるメール配信のトランジションとリンクします。

   ![](assets/use_case_abtesting_createdeliveries_001.png)

1. 配信をダブルクリックして開きます。
1. ドロップダウンリストで、配信 A のテンプレートを選択します。

   ![](assets/use_case_abtesting_createdeliveries_003.png)

1. 「**[!UICONTROL 続行]**」をクリックして配信を表示し、保存します。

   ![](assets/use_case_abtesting_createdeliveries_002.png)

1. 母集団 B 用の「**[!UICONTROL 分割]**」アクティビティのトランジションを 2 番目のメール配信にリンクします。

   ![](assets/use_case_abtesting_createdeliveries_004.png)

1. 配信を開き、配信 B のテンプレートを選択し、配信を保存します。

   ![](assets/use_case_abtesting_createdeliveries_005.png)

1. その他の母集団用のトランジションを「**[!UICONTROL 待機]**」アクティビティとリンクします。

   ![](assets/use_case_abtesting_createdeliveries_006.png)

1. **[!UICONTROL 待機]**&#x200B;アクティビティを開き、5 日の待機期間を設定します。

   ![](assets/use_case_abtesting_createdeliveries_007.png)

1. 「**[!UICONTROL 待機]**」アクティビティを「**[!UICONTROL JavaScript コード]**」アクティビティとリンクします。

   ![](assets/use_case_abtesting_createdeliveries_008.png)

これで、スクリプトを作成できます。 [詳細情報](a-b-testing-uc-script.md)。
