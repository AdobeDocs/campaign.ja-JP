---
product: campaign
title: レポートでのコンテキストの使用
description: レポートでのコンテキストの使用方法を学ぶ
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: a19e2843-d3f9-48c3-af72-cc1bc54f6360
TQID: 'https://experienceleague.adobe.com/xFtDxJJKoG88QlTs6AFZtHuxOEGfGtEHqEfnEarJYwY'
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
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '574'
ht-degree: 93%
---
# レポートでのコンテキストの使用{#using-the-context}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、テーブルやグラフでデータを直接フィルタリングし、レポートコンテキストからデータを使用して、別のクエリを使用せずにレポートに表示するデータを事前に選択できるようにする方法を説明します。

>[!ENDSHADEBOX]

データを&#x200B;**[!UICONTROL テーブル]**&#x200B;や&#x200B;**[!UICONTROL グラフ]**&#x200B;の形式で表す場合は、新しいクエリ（[データに対する直接フィルターの定義](#defining-a-direct-filter-on-data)を参照）またはレポートコンテキスト（[コンテキストデータの使用](#using-context-data)を参照）の 2 つのソースからデータを取得できます。

## データに対する直接フィルターの定義 {#defining-a-direct-filter-on-data}

### データのフィルタリング {#filtering-data}

レポートを作成する際、**[!UICONTROL クエリ]**&#x200B;タイプのアクティビティの使用は、必須ではありません。 レポートを構成するテーブルやグラフで、データを直接フィルターできます。

これによって、レポートに表示するデータを、レポートの&#x200B;**[!UICONTROL ページ]**&#x200B;アクティビティを通じて直接選択できます。

それには、「**[!UICONTROL データ]**」タブの「**[!UICONTROL データをフィルター]**」リンクをクリックします。式エディターが開き、分析対象となるデータに対するクエリを定義できます。

![](assets/reporting_filter_data_from_page.png)

### 例：グラフでのフィルターの使用 {#example--use-a-filter-in-a-chart}

次の例では、フランスに居住し、この 1 年間に購入した受信者のプロファイルのみを表示するグラフを作成します。

このフィルターを定義するには、チャートにページアクティビティを追加し、それを編集します。 「**[!UICONTROL データをフィルター]**」リンクをクリックし、表示するデータに合致するフィルターを作成します。 Adobe Campaign でのクエリの作成について詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/query/query-editor){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

![](assets/s_ncs_advuser_report_wizard_029.png)

ここでは、選択した受信者の市区町村別の分類を表示します。

![](assets/reporting_graph_with_2vars.png)

レンダリングは、次のようになります。

![](assets/reporting_graph_with_2vars_preview.png)

### 例：ピボットテーブルでのフィルターの使用 {#example--use-a-filter-in-a-pivot-table}

この例では、フィルターを使用することで、パリ以外に居住している顧客のみをピボットテーブルに表示できます。事前に別のクエリを使用する必要はありません。

次の手順に従います。

1. チャートにページアクティビティを追加し、編集します。
1. ピボットテーブルを作成します。
1. 「**[!UICONTROL データ]**」タブに移動し、使用するキューブを選択します。
1. 「**[!UICONTROL データをフィルター]**」リンクをクリックし、会社のリストから ADOBE を削除するように次のようなクエリを定義します。

   ![](assets/s_ncs_advuser_report_display_03.png)

フィルター条件を満たす受信者のみレポートに表示されます。

![](assets/s_ncs_advuser_report_display_04.png)

## コンテキストデータの使用 {#using-context-data}

データを&#x200B;**[!UICONTROL テーブル]**&#x200B;や&#x200B;**[!UICONTROL グラフ]**&#x200B;の形式で表す場合は、そのデータをレポートコンテキストから取得できます。

テーブルやグラフを含んだページでは、「**[!UICONTROL データ]**」タブでデータソースを選択できます。

![](assets/s_ncs_advuser_report_datasource_3.png)

* 「**[!UICONTROL 新しいクエリ]**」オプションを選択すると、データを収集するためのクエリを作成できます。 詳しくは、[データに対する直接フィルターの定義](#defining-a-direct-filter-on-data)を参照してください。
* 「**[!UICONTROL コンテキストデータ]**」オプションを選択すると、入力データを使用できます。レポートのコンテキストは、グラフやテーブルを含むページのインバウンドトランジションに含まれる情報と一致します。 このコンテキストには、例えば、**[!UICONTROL ページ]**&#x200B;アクティビティの前に配置された&#x200B;**[!UICONTROL クエリ]**&#x200B;アクティビティで収集されたデータが含まれている可能性があります。その場合、レポートに関係のあるテーブルやフィールドを指定する必要があります。

例えば、クエリボックスで、受信者に次のようなクエリを作成します。

![](assets/s_ncs_advuser_report_datasource_2.png)

次に、レポートのデータソースを指定します。ここでは、「**[!UICONTROL コンテキストのデータ]**」とします。

データの場所は自動的に推測されます。 必要に応じて、データパスを指定できます。

![](assets/s_ncs_advuser_report_datasource_4.png)

統計に関係のあるデータを選択する場合、使用可能なフィールドは、クエリで指定されたデータと一致します。

![](assets/s_ncs_advuser_report_datasource_1.png)
