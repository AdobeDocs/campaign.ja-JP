---
product: campaign
title: 分析するデータの収集
description: 分析するデータの収集
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: cf621374-88f9-4def-8bea-87e0ea69ecd3
TQID: 'https://experienceleague.adobe.com/fk2YgX6UDVDTKH7v2Lcq01QAK7tElhnPkSvrpn25nzk'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '593'
ht-degree: 88%
---
# 分析するデータの収集{#collecting-data-to-analyze}

>[!BEGINSHADEBOX]

**このページ：** データベース スキーマ、インポートされたリスト、またはキューブからレポート データを収集する方法を説明します。また、クエリをフィルタリングして、データベース全体でクエリを実行しないようにします。

>[!ENDSHADEBOX]

レポートの作成に使用するデータは、レポートページで直接選択することも（詳しくは、[コンテキストの使用](using-the-context.md)を参照）、1 つまたは複数のクエリで収集することもできます。

このアクティビティは、3 つの異なる方法を提供します。

1. データベースのデータを使用してクエリを作成する。
1. リストに含まれているデータを処理する。
1. 既存のキューブに格納されているデータを使用する。

このうちのどの方法を選択するかは、計算のタイプ、データ量、データの永続性などによって決まります。これらの要因をすべて慎重に検討して、Adobe Campaign データベースに過大な負荷をかけないようにすると共に、レポートの生成と操作を最適化する必要があります。 詳しくは、[このページ](best-practices.md#optimizing-report-creation)を参照してください。

どの場合でも、データは&#x200B;**[!UICONTROL クエリ]**&#x200B;タイプのアクティビティで収集されます。

![](assets/reporting_query_edit.png)

このデータ選択モードが関係してくるのは、データベースのデータを使用してレポートのデータを収集または作成する必要がある場合です。 場合によっては、レポートで使用されている要素から直接データを選択することもできます。 例えば、グラフを挿入した場合、そのソースデータを直接選択できます。 詳しくは、[コンテキストの使用](using-the-context.md)を参照してください。

## スキーマからのデータの使用 {#using-the-data-from-a-schema}

データベーススキーマにリンクしているデータを使用するには、クエリエディターで適切なオプションを選択し、適用するクエリを設定します。

次の例では、データベース内のプロファイルの中から各国の受信者の数を収集できます。 次に、それらを表形式でレポートに表示できます。

![](assets/reporting_query_from_schema.png)

## インポートしたリストの使用 {#using-an-imported-list}

レポートを作成するために、インポートしたデータのリストからデータを使用できます。

それには、クエリボックスで「**[!UICONTROL インポートしたリストを使用]**」オプションを選択し、該当するリストを選択します。

![](assets/reporting_query_from_list.png)

「**[!UICONTROL クエリを編集]**」リンクをクリックして、このリスト内の要素の中からレポート作成用に収集するデータを定義します。

## キューブの使用 {#using-a-cube}

クエリを定義するためにキューブを選択できます。

![](assets/reporting_query_from_cube.png)

キューブを使用すると、データベースの調査および分析機能を拡張できると同時に、レポートやテーブルの設定がエンドユーザーにとってより簡単になります。完全に設定された既存のキューブを選択して、そのキューブの計算、測定および統計を使用するだけです。 キューブの作成について詳しくは、[この節](gs-cubes.md)を参照してください。

「**[!UICONTROL クエリを編集]**」リンクをクリックして、レポートで表示または使用する指標を選択します。

![](assets/reporting_query_from_cube_edit_query.png)

>[!NOTE]
>
>データトポロジ（FDAまたはFFDA）に応じて、キューブをSnowflakeに保存し、分析クエリのパフォーマンスを向上させることができます。 1つのキューブでは、ローカルデータベースとSnowflakeのデータを組み合わせることはできません。

## クエリでのフィルターオプション {#filtering-options-in-the-queries}

データベース全体に対してクエリを実行しないようにするために、データをフィルターする必要があります。

### 簡易フィルター {#simplified-filter}

「**[!UICONTROL コンテキストで自動的にフィルター]**」オプションを選択すると、ツリーの特定のノード（リスト、受信者、配信など）からレポートにアクセスできるようになります。

「**[!UICONTROL 選択したフォルダーに限定]**」オプションを選択すると、フォルダーを指定し、その中身だけを考慮に入れることができます。 これによって、次に示すように、レポートのデータをフィルターして、ツリー内のいずれかのフォルダーに含まれるデータのみを表示できます。

![](assets/reporting_control_folder.png)

### 収集するデータの量の制限 {#limiting-the-amount-of-data-collected}

クエリで抽出するレコードの数を次の結果制限オプションで設定できます。

* 「**[!UICONTROL 最初のレコードに制限]**」を使用すると、1 レコードのみ抽出されます。
* 「**[!UICONTROL サイズ]**」を使用すると、設定した数のレコードが抽出されます。
