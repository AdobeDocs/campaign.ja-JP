---
product: campaign
title: オーディエンスのインポートおよびエクスポート
description: オーディエンスのインポートおよびエクスポート
feature: Audiences
version: Campaign v8, Campaign Classic v7
audience: integrations
content-type: reference
topic-tags: audience-sharing
exl-id: c2293fc5-c9ba-4a73-8f39-fa7cdd06e8dd
TQID: 'https://experienceleague.adobe.com/bOM6WFh4gyejeYtHdOSBO3jbY4LFvLB--P5pxN5t5O0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 94%
---
# オーディエンスのインポートおよびエクスポート{#importing-and-exporting-audiences}

>[!BEGINSHADEBOX]

**このページ：** Audience ManagerからAdobe Campaignにオーディエンスを読み込み、ワークフローを使用してCampaign オーディエンスを書き出し、同期後に新しいオーディエンスを検索して使用できるようにする方法を説明します。

>[!ENDSHADEBOX]

## オーディエンスのインポート {#importing-an-audience}

受信者リストを使用して、Audience Manager から Adobe Campaign にオーディエンスとセグメントをインポートできます。

1. Adobe Campaign のエクスプローラーで、**[!UICONTROL プロファイルとターゲット]**／**[!UICONTROL リスト]**&#x200B;ノードに移動します。
1. アクションバーで、 **[!UICONTROL 新規]**／**[!UICONTROL 共有オーディエンスを作成]**&#x200B;を選択します。

   ![](assets/aam_import_audience.png)

1. 開いたウィンドウで、「**[!UICONTROL 共有オーディエンスを選択]**」をクリックして、他の [!DNL Adobe CX Enterprise] ソリューションから使用可能な共有オーディエンス／セグメントのリストに移動します。
1. オーディエンスを選択し、確定します。 オーディエンスの情報は自動的に追加されます。

   共有オーディエンスをインポートするには、Admin Console で&#x200B;**[!UICONTROL オーディエンスライブラリ]**&#x200B;製品を割り当てられた、Audience Manager の管理者である必要があります。 詳しくは、[Admin Console のドキュメント](https://helpx.adobe.com/jp/enterprise/managing/user-guide.html)を参照してください。

   ![](assets/aam_import_audience_3.png)

1. 「**[!UICONTROL AMC データソース]**」フィールドから AMC データソースを選択し、予測されるデータタイプを定義します。

   ![](assets/aam_import_audience_2.png)

1. オーディエンスを保存します。

オーディエンスはテクニカルワークフローを使用してインポートされます。 インポートされたリストには、AMC データソースを使用して紐付けできる要素が含まれています。 Adobe Campaign が認識しない要素はインポートされません。

Audience Manager からセグメントを直接インポートする場合は、インポートプロセスで同期に 24～36 時間かかります。 同期が終了すると、Adobe Campaign で新しいオーディエンスを検索したり、使用したりできます。

>[!NOTE]
>
>Adobe Analytics から Adobe Campaign にオーディエンスをインポートする場合は、最初に Audience Manager でそれらのオーディエンスを共有する必要があります。 このプロセスには 12～24 時間を要し、Campaign との同期にはさらに 24～36 時間が必要です。
>
>場合により、オーディエンスの共有プロセスは最大 60 時間に及ぶことがあります。 Audience Manager での Adobe Analytics オーディエンスの共有について詳しくは、[Adobe Analytics ドキュメント](https://experienceleague.adobe.com/docs/analytics/components/segmentation/segmentation-workflow/seg-publish.html?lang=ja){target="_blank"}を参照してください。

オーディエンスデータは、同期されるたびに完全に置き換えられます。 インポートできるのはセグメントのみです。 キーと値のペア、特性、ルールなどの詳細データはサポートされません。

## オーディエンスのエクスポート {#exporting-an-audience}

ワークフローを使用して、Adobe Campaign から Audience Manager にオーディエンスをエクスポートできます。 ワークフローの作成と使用に関するプロセスについて詳しくは、[Campaign v8 ドキュメント](../../automation/workflow/build-a-workflow.md)を参照してください。 エクスポートされたオーディエンスは、セグメントとして保存されます。

1. 新しいターゲティングワークフローを作成します。
1. 使用可能な異なるアクティビティを使い、一連の受信者をターゲットにします。
1. ターゲティングした後、**[!UICONTROL 共有オーディエンスを更新]**&#x200B;アクティビティをドラッグ＆ドロップして開きます。

   ![](assets/aam_export_example.png)

1. 「**[!UICONTROL 共有オーディエンスを選択]**」オプションを使用して、エクスポートするオーディエンスを定義します。 表示されるウィンドウで、既存オーディエンスを選択したり、新規オーディエンスを作成したりできます。

   既存オーディエンスを選択した場合、新規レコードだけがオーディエンスに追加されます。

   受信者リストを新規オーディエンスにエクスポートするには、「**[!UICONTROL セグメント名]**」フィールドを入力し、新しく作成されたオーディエンスを選択する前に「**[!UICONTROL 作成]**」をクリックします。

   ウィンドウの右上にあるチェックマークシンボルをクリックし、次に「**[!UICONTROL OK]**」ボタンをクリックして操作を終了します。

1. 予測されるデータタイプを指定するには、「**[!UICONTROL AMC データソース]**」を選択します。 スキーマは自動的に決定されます。

   ![](assets/aam_export_audience_activity.png)

1. オーディエンスを保存します。

オーディエンスがエクスポートされます。 オーディエンス保存アクティビティには、アウトバンドトランジションが 2 種類あります。 主なトランジションは、エクスポートに成功した受信者を含みます。 追加トランジションは、訪問者 ID または宣言済み ID でマッピングできなかった受信者を含みます。

ソリューション間の同期には 24～36 時間かかります。 同期が終了すると、新しいオーディエンスを検索できるようになり、そのオーディエンスを他の [!DNL CX Enterprise] ソリューションで再利用することができます。 Adobe Campaign の共有オーディエンスを使用する方法について詳しくは、この[ドキュメント](https://experienceleague.adobe.com/ja/docs/core-services/interface/services/audiences/create){target="_blank"}を参照してください。

>[!NOTE]
>
>紐付けするには、レコードに Adobe Experience Cloud ID（「訪問者 ID」または「宣言済み ID」）が必要です。 Adobe Experience Cloud ID がないレコードは、オーディエンスのエクスポートおよびインポート中に無視されます。
