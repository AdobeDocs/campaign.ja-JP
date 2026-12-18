---
product: campaign
title: 分析レポートの管理と設定
description: 分析レポートの管理と設定
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: d133efec-33e1-4711-a90f-e40385059386
TQID: 'https://experienceleague.adobe.com/031f3x-e6Az-CQMGiQVY0n7xazEo8ijHPz8VEsTbgt0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '922'
ht-degree: 97%
---
# 分析レポートの管理と設定 {#processing-a-report}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;分析レポートを保存する方法、レイアウトとグラフのオプションを設定する方法、およびデータを保存してレポート結果を比較するための分析をアーカイブする方法を説明します。

>[!ENDSHADEBOX]

## 分析レポートの保存 {#saving-an-analysis-report}

適切な権限がある場合は、テンプレートから作成した分析レポートを保存できます。また、Excel、PDF、OpenOffice のいずれかのフォーマットでレポートをエクスポートすることもできます。

レポートを保存するには、「**[!UICONTROL 保存]**」をクリックし、レポートにラベルを設定します。

レポートの履歴を作成して保存時にレポートの値を確認する場合は、「**[!UICONTROL データも保存]**」を選択します。 詳しくは、[分析レポートのアーカイブ](#archiving-analysis-reports)を参照してください。

「**[!UICONTROL このレポートの共有]**」オプションを選択すると、他のオペレーターがレポートにアクセスできるようになります。

![](assets/s_ncs_user_report_wizard_010.png)

保存後は、このレポートを再利用して、他の分析レポートを生成できます。

![](assets/s_ncs_user_report_wizard_08a.png)

このレポートに変更を加えるには、Adobe Campaign ツリーの&#x200B;**[!UICONTROL 管理／設定／レポート]**&#x200B;ノード（オペレーターに編集権限がある最初の「レポート」タイプフォルダー）を編集します。 詳しくは、[記述的分析レポートのレイアウト設定](#configuring-the-layout-of-a-descriptive-analysis-report)を参照してください。

## 分析レポートの追加設定 {#analysis-report-additional-settings}

記述的分析レポートをいったん保存したら、そのレポートのプロパティを編集したり、追加オプションにアクセスしたりできます。

![](assets/s_ncs_user_report_wizard_08b.png)

これらのオプションは標準レポートの場合と同じです。詳しくは、[このページ](properties-of-the-report.md)を参照してください。

## 記述的分析レポートのレイアウト設定 {#configuring-the-layout-of-a-descriptive-analysis-report}

記述的分析のグラフやテーブルにおけるデータの表示やレイアウトをパーソナライズできます。 すべてのオプションには、Adobe Campaign ツリーを通じて、各レポートの「**[!UICONTROL 編集]**」タブでアクセスします。

### 分析レポートの表示モード {#analysis-report-display-mode}

**[!UICONTROL 定性配分]**&#x200B;テンプレートを使用してレポートを作成する場合、テーブルとグラフの表示モードがデフォルトで選択されています。 1 つの表示モードだけでよい場合は、それ以外のボックスのチェックをオフにします。 つまり、チェックを入れた表示モードのタブだけが使用可能になります。

![](assets/s_ncs_advuser_report_display_01.png)

レポートのスキーマを変更するには、「**[!UICONTROL リンクを選択]**」をクリックし、データベースの別のテーブルを選択します。

![](assets/s_ncs_advuser_report_display_02.png)

### 分析レポートの表示設定 {#analysis-report-display-settings}

統計や小計の表示／非表示を切り替えたり、統計の方向を選択したりできます。

![](assets/s_ncs_advuser_report_display_05.png)

統計を作成するときに、そのラベルをパーソナライズできます。

![](assets/s_ncs_advuser_report_display_06.png)

その名前はレポートに表示されます。

![](assets/s_ncs_advuser_report_display_07.png)

ただし、ラベルと小計の表示オプションのチェックをオフにした場合、それらはレポートには表示されません。 テーブルのセルの上にマウスポインターを置くと、統計の名前がツールチップに表示されます。

![](assets/s_ncs_advuser_report_display_08.png)

デフォルトでは、統計はオンラインで表示されます。 統計の方向を変更するには、ドロップダウンリストから適切なオプションを選択します。

![](assets/s_ncs_advuser_report_wizard_035a.png)

次の例では、統計が各列に表示されています。

![](assets/s_ncs_advuser_report_wizard_035.png)

### 分析レポートのデータレイアウト {#analysis-report-data-layout}

記述的分析テーブルで直接データのレイアウトをパーソナライズできます。 それには、対象となる変数を右クリックします。 以下のうち、使用可能なオプションをドロップダウンメニューから選択します。

* 「**[!UICONTROL ピボット]**」：変数の軸を変更します。
* 「**[!UICONTROL 上]**」／「**[!UICONTROL 下]**」：異なる行の変数を交換します。
* 「**[!UICONTROL 右へ移動]**」／「**[!UICONTROL 左へ移動]**」：異なる列の変数を交換します。
* 「**[!UICONTROL 回転]**」：変数の軸を反転させます。
* 「**[!UICONTROL A から Z の順に並べ替え]**」：変数値を昇順に並べ替えます。
* 「**[!UICONTROL Z から A の順に並べ替え]**」：変数値を降順に並べ替えます。

  ![](assets/s_ncs_advuser_report_wizard_016.png)

初期の表示に戻すには、表示を更新します。

### 分析レポートのグラフオプション {#analysis-report-chart-options}

グラフにおけるデータの表示をパーソナライズできます。 それには、グラフタイプの選択段階で使用可能な「**[!UICONTROL バリエーション]**」リンクをクリックします。

![](assets/s_ncs_advuser_report_wizard_3c.png)

次のオプションを使用できます。

* ウィンドウの上部のセクションでグラフの表示領域を変更できます。
* デフォルトでは、グラフにラベルが表示されます。 「**[!UICONTROL ラベルを表示]**」オプションのチェックをオフにすることで、ラベルを非表示にすることができます。
* 「**[!UICONTROL 値を累積]**」オプションでは、系列間で値を合計できます。
* グラフの凡例を表示するかどうかを決めることができます。凡例を非表示にするには、該当するオプションのチェックをオフにします。 デフォルトでは、凡例はグラフの外側の右上隅に表示されます。

  表示スペースの節約のために、凡例をグラフの上部に表示することもできます。 それには、「**[!UICONTROL グラフに含める]**」オプションを選択します。

  **[!UICONTROL キャプションの位置]**&#x200B;ドロップダウンリストで垂直および水平方向の整列を選択します。

  ![](assets/s_ncs_advuser_report_wizard_3d.png)

## 分析レポートのエクスポート {#exporting-an-analysis-report}

分析レポートのデータをエクスポートするには、ドロップダウンリストをクリックし、希望する出力フォーマットを選択します。

![](assets/s_ncs_user_report_wizard_09.png)

詳しくは、[このページ](actions-on-reports.md)を参照してください。

## 既存のレポートおよび分析の再利用 {#re-using-existing-reports-and-analyses}

Adobe Campaign に既に格納されている既存のレポートを使用して、データに関する記述的分析レポートを作成できます。 このモードが可能なのは、分析が既に保存されている場合か、レポートが既に作成され、記述的分析アシスタントでアクセスできるように設定されている場合です。

記述的分析の保存方法については、[分析レポートの保存](#saving-an-analysis-report)を参照してください。

記述的分析レポートを作成するには、ワークフロートランジションか&#x200B;**[!UICONTROL ツール／記述的分析]**&#x200B;メニューを使用して、記述的分析アシスタントを実行する必要があります。

1. 「**[!UICONTROL 既存の分析またはレポート]**」を選択し、「**[!UICONTROL 次へ]**」をクリックします。
1. これで、使用可能なレポートのリストにアクセスできます。 生成するレポートを選択します。

   ![](assets/s_ncs_user_report_wizard_01.png)

## 分析レポートをアーカイブ {#archiving-analysis-reports}

既存の分析に基づいて記述的分析を作成する場合は、アーカイブを作成してデータを格納したりレポートの結果を比較したりできます。

履歴を作成するには、次の手順に従います。

1. 既存の分析を開くか、新しい記述的分析アシスタントを作成します。
1. レポート表示ページで、次に示すように、ツールバーにある履歴作成ボタンをクリックして、確認します。

   ![](assets/reporting_descriptive_historize_icon.png)

1. アーカイブアクセスボタンを使用すると、以前の分析を表示できます。

   ![](assets/reporting_descriptive_historize_access.png)
