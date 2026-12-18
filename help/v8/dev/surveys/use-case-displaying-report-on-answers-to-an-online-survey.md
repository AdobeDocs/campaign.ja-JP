---
product: campaign
title: ユースケース：オンライン調査への回答に関するレポートの表示
description: ユースケース：オンライン調査への回答に関するレポートの表示
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '717'
ht-degree: 63%
---
# ユースケース：オンラインサーベイへの回答に関するレポートの表示{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、リスト内のアンケートの回答を収集するワークフローを作成し、リストからキューブを作成し、ピボットテーブルを含むレポートを作成して、回答の内訳を表示する方法を説明します。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>調査は、[Campaign FFDA デプロイメント &#x200B;](../../architecture/enterprise-deployment.md)では利用できません。



専用レポートを使用して、Adobe Campaign の調査に対する回答を収集して分析できます。

次の例では、オンライン調査に対する回答を収集し、ピボットテーブルに表示します。

次の手順に従います。

1. 調査への回答を復元するワークフローを作成し、回答をリストに格納します。
1. リスト内のデータを使用してキューブを作成します。
1. ピボットテーブルを含んだレポートを作成し、回答の分類を表示します。

このユースケースに取りかかる前に、調査と分析可能な一連の回答にアクセスできる必要があります。

>[!NOTE]
>
>このユースケースは、**調査マネージャー**&#x200B;オプションを入手した場合にのみ、実行できます。 使用許諾契約書を確認してください。

## 手順 1 - データ収集およびストレージワークフローの作成 {#step-1---creating-the-data-collection-and-storage-workflow}

調査への回答を収集するには、次の手順に従います。

1. ワークフローを作成し、**[!UICONTROL 調査の回答]**&#x200B;アクティビティを追加します。 このアクティビティの使用について詳しくは、[収集したデータの使用](publish-track-and-use-collected-data.md#using-the-collected-data)を参照してください。
1. このアクティビティを編集し、分析対象となる回答が得られた調査を選択します。
1. 「**[!UICONTROL すべての回答データを選択]**」オプションを有効にして、すべての情報を収集します。

   ![&#x200B; アンケートが選択され、Selectのすべての回答データが有効になっているオンライン調査ワークフローのアンケート回答アクティビティ。](assets/reporting_usecase_1_01.png)

1. 抽出する列をSelectします（この場合は、アーカイブされたすべてのフィールドを選択します）。 これらが、回答が含まれるフィールドになります。

   ![出力列に追加するアーカイブ済みフィールドを選択するためのSelectの追加列ダイアログ。](assets/reporting_usecase_1_02.png)

1. 回答収集ボックスを設定したら、データを保存するための&#x200B;**[!UICONTROL リスト更新]**&#x200B;タイプのアクティビティを追加します。

   ![&#x200B; リスト更新アクティビティに結果の移行によってリンクされたアンケート回答アクティビティを含むワークフロー。](assets/reporting_usecase_1_04.png)

   このアクティビティで、更新するリストを指定し、「**[!UICONTROL 存在する場合、リストをパージして再利用 (存在しない場合、リストに追加)]**」オプションのチェックをオフにします。回答は既存のテーブルに追加されます。 このオプションを選択すると、キューブ内のリストを参照できるようになります。 このリストにリンクされたスキーマは、更新のたびに再生成されることはありません。これにより、このリストを使用しているキューブの整合性が保証されます。

   ![&#x200B; リストの更新ダイアログで「削除」を選択し、リストが存在する場合はリストを再利用して消去し、回答をリストに追加します。](assets/reporting_usecase_1_03.png)

1. ワークフローを開始して、その設定を確認します。

   リストの更新にアンケート回答が接続された![&#x200B; オンライン調査ワークフロー図。開始する準備ができました。](assets/reporting_usecase_1_05.png)

   指定されたリストが作成され、その中に、調査への回答のスキーマが格納されています。

1. スケジューラーを追加して、毎日の回答収集とリストの更新を自動化します。

   **[!UICONTROL リスト更新]**&#x200B;アクティビティと&#x200B;**[!UICONTROL スケジューラー]**&#x200B;アクティビティについて詳しくは、次を参照してください。

## 手順 2 - キューブおよびその測定と指標の作成 {#step-2---creating-the-cube--its-measures-and-its-indicators}

次に、キューブを作成し、その測定を設定できます。これらの測定は、レポートに表示される指標の作成に使用されます。 キューブの作成と設定について詳しくは、[&#x200B; キューブの基本を学ぶ](../../reporting/gs-cubes.md)を参照してください。

この例では、キューブは、先ほど作成したワークフローから提供されるリスト内のデータに基づいています。

![&#x200B; キューブダイアログは、「リストを使用」を選択し、「WEB REP リスト」をファクトリストとして使用してオンライン調査に回答します。](assets/reporting_usecase_2_01.png)

ディメンションと、レポートに表示する測定を定義します。 ここでは、回答者の契約日と国名を表示します。

![国と部署を含むキューブディメンションのタブ、および回答された2016年の契約と2017年の契約を含む測定のタブ。](assets/reporting_usecase_2_02.png)

「**[!UICONTROL プレビュー]**」タブでは、レポートのレンダリングを制御できます。

## 手順 3 - レポートの作成とテーブル内のデータレイアウトの設定 {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

次に、このキューブに基づくレポートを作成し、データと情報を処理します。

![回答オンラインアンケートキューブテンプレートと「作成」ボタンを選択して、新しいレポートページを作成します。](assets/reporting_usecase_3_01.png)

表示する情報を必要に応じて調整します。

![2016年と2017年のオンライン調査レポートの国別の契約数の表。国別ディメンションが行に表示されます。](assets/reporting_usecase_3_02.png)
