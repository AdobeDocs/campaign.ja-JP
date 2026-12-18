---
product: campaign
title: フィルターの作成
description: カスタムテーブルのフィルターを作成する方法を説明します
feature: Profiles, Custom Resources
version: Campaign v8, Campaign Classic v7
role: Developer
exl-id: 6fad3dac-9af0-4796-adcf-d1de4b255aca
TQID: 'https://experienceleague.adobe.com/o8D1KiuODDNW87aki7q7ZaRU0vNITegmsMRCJ08YUzo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '139'
ht-degree: 2%
---
# フィルターの作成{#creating-filters}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;新しい受信者テーブルの定義済みフィルターを作成して、受信者のセグメントと同じ機能を持つターゲット選択ウィンドウで使用できるようにする方法を説明します。

>[!ENDSHADEBOX]

Adobe Campaignで提供される組み込みの受信者テーブルと同様に、新しい受信者テーブルには、事前に定義されたフィルターのバッチが送信される場合があります。

これらのフィルターは、受信者のセグメントと同じ機能（パラメーター入力フォーム、フォルダーなどを使用）を持つターゲット選択ウィンドウで使用できます。

1. **[!UICONTROL 管理/設定/定義済みフィルター]** ノードに移動します。
1. 新しいフィルターを作成します。
1. フィルターの&#x200B;**[!UICONTROL ラベル]**&#x200B;を入力し、**[!UICONTROL ドキュメントタイプ]** フィールドで外部受信者テーブルと一致するスキーマを選択します。
1. スキーマのフィールドに基づいて&#x200B;**[!UICONTROL フィルター条件]**&#x200B;を作成します。
1. フィルターを保存します。
