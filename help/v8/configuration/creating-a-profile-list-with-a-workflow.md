---
product: campaign
title: ワークフローを使用したプロファイルリストの作成
description: ワークフローでプロファイルリストを作成する方法を説明します
feature: Workflows, Profiles
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 6b308299-4d07-4c9e-bd2f-a0860c41cf02
TQID: 'https://experienceleague.adobe.com/km2D2qnUAdgDCauLUYcWSC-J567twPEyvaZBsLDAOKA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '242'
ht-degree: 11%
---
# ワークフローを使用したプロファイルリストの作成{#creating-a-profile-list-with-a-workflow}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、クエリ アクティビティとリスト更新アクティビティを使用してターゲティング ワークフローを構築し、新しい受信者テーブルに基づいてリスト タイプ リスト リストを作成できるように実行する方法を説明します。

>[!ENDSHADEBOX]

新しい受信者テーブルに基づいて&#x200B;**[!UICONTROL リスト]**&#x200B;型リストを作成するには、リストを生成するターゲティングワークフローを作成する必要があります。

Campaignのリストについて詳しくは、[この節](../audiences/create-audiences.md#create-a-list-of-contacts)を参照してください。

![](assets/how-to-video.png) [ビデオでこの機能を確認する](../audiences/create-audiences.md#create-a-list-wf)

ターゲティングワークフローを作成し、カスタム受信者テーブルで受信者を更新するには、次の手順に従います。

1. エクスプローラーの&#x200B;**[!UICONTROL プロファイルとターゲット/ジョブ/ターゲティングワークフロー]** ノードに移動します。
1. 新しいターゲティングワークフローを作成します。
1. **クエリ** アクティビティを配置し、その後&#x200B;**リスト更新** アクティビティを配置します。

   ![](assets/mapping_create_list_workflow01.png)

1. **クエリ** アクティビティをダブルクリックし、**[!UICONTROL クエリを編集]**&#x200B;をクリックして、新しい受信者テーブルのスキーマに基づいてターゲティングディメンションを選択します（この例では&#x200B;**個人**）。 「**[!UICONTROL 完了]**」をクリックして確定します。

   ![](assets/mapping_create_list_workflow03.png)

1. 「**リストの更新**」アクティビティをダブルクリックし、「必要に応じてリストを作成（計算名） ]**」ラジオボタンを選択します。**[!UICONTROL 

   ![](assets/mapping_create_list_workflow02.png)

1. 新しいリストの作成フォルダーを選択します。
1. ワークフローを実行してリストを作成します。
1. **[!UICONTROL リスト更新]** アクティビティ中に選択したツリーのノードの結果を表示します。

   ダッシュボードでは、次に示すように、リストの基となるスキーマを指定します。

   ![](assets/mapping_list_view.png)
