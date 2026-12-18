---
product: campaign
title: データの読み込み（RDBMS）
description: データ読み込み（RDBMS）ワークフローアクティビティの詳細を説明します
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2d650573-f630-4aba-bd40-2db88ef1c346
TQID: 'https://experienceleague.adobe.com/3FkutZSFu-yv9yuqmqQoxVrGaEVJrVuErmEC95JbVTM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '286'
ht-degree: 70%
---
# データの読み込み（RDBMS）{#data-loading-rdbms}

>[!BEGINSHADEBOX]

**このページ：** データソースとテーブルを選択し、収集するデータを選択し、フィルターを定義して、外部データベースに直接アクセスし、ターゲティングに必要なデータのみを収集できるようにする方法を説明します。

>[!ENDSHADEBOX]

「**[!UICONTROL データの読み込み（RDBMS）]**」アクティビティでは、外部データベースに直接アクセスし、ターゲティングに必要なデータを収集できます。

パフォーマンスを向上させるには、外部データベースのデータを使用できるクエリアクティビティの使用をお勧めします。 詳しくは、[外部データベースへのアクセス（FDA）](accessing-an-external-database-fda.md)を参照してください。

手順は以下のようになります。

1. リストからデータソースを選択し、抽出するデータが含まれるテーブル名を入力します。

   ![共有外部データソースを選択し、テーブル名nmsrecipientを指定したデータ読み込み（RDBMS）アクティビティ。](assets/s_advuser_wf_sgbd_sample_1.png)

   対応するフィールドに入力したテーブル名は、外部テンプレート内のデータを収集するテンプレートとして使用されます。 ワークフローによって処理されるテーブル名は、データの読み取りアクティビティのインバウンドトランジションによって自動生成または伝達されます。 使用するテーブルを選択するには、「**[!UICONTROL 詳細...]**」リンクをクリックし、「**[!UICONTROL トランジションで指定]**」または「**[!UICONTROL 手動で指定]**」オプションを選択します。

   ![&#x200B; テーブル名の選択の詳細パラメーター：テンプレートと同じ、遷移で指定された、明示的な](assets/s_advuser_wf_sgbd_sample_5.png)

1. 「**[!UICONTROL 抽出する列を選択...]**」リンクをクリックして、収集するデータをデータベース内で選択します。

   ![使用可能なフィールドと抽出用に選択した出力列を一覧表示する追加の列ウィンドウを選択します。](assets/s_advuser_wf_sgbd_sample_2.png)

1. このデータに対してフィルターを定義できます。 それには、「**[!UICONTROL クエリを編集....]**」リンクをクリックします。

   このように収集されたデータは、ワークフローのライフサイクルを通じて使用できます。
