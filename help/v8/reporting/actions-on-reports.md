---
product: campaign
title: レポートに対するアクション
description: レポートに対するアクション
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: b30cdeaf-4ad6-473d-bdbc-91984755b609
TQID: 'https://experienceleague.adobe.com/ds9tKPie-3bcx7H-4tyN2Naq4SgX1ZXJavXvMTYVu8A'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '633'
ht-degree: 90%
---
# レポートに対するアクション{#actions-on-reports}

>[!BEGINSHADEBOX]

**このページ：** レポートをExcel、PDFまたはOpenOffice形式で書き出し、印刷し、レポート アーカイブを作成して、様々な期間でレポートを表示できるようにする方法を説明します。

>[!ENDSHADEBOX]

レポートを表示している際に、ツールバーを使用すると、一定数のアクションを実行できます。 次に、それらについて説明します。

![](assets/s_ncs_advuser_report_wizard_2.png)

ツールバーでは、レポートのエクスポート、印刷、アーカイブ、Web ブラウザーでの表示などをおこなうことができます。

![](assets/s_ncs_advuser_report_wizard_04.png)

## レポートのエクスポート {#exporting-a-report}

レポートのエクスポートフォーマットをドロップダウンリストから選択します。 .xls、.pdf、.ods のいずれかです。

![](assets/s_ncs_advuser_report_wizard_06.png)

レポートが複数のページで構成されている場合は、ページごとに操作を繰り返す必要があります。

レポートを PDF、Excel、OpenOffice のいずれかのフォーマットにエクスポートすることを考慮して、レポートを設定できます。 Adobe Campaign エクスプローラーを開き、該当するレポートを選択します。

レポートの&#x200B;**[!UICONTROL ページ]**&#x200B;アクティビティを介して、「**[!UICONTROL 詳細設定]**」タブでエクスポートオプションにアクセスします。

**[!UICONTROL 用紙]**&#x200B;と&#x200B;**[!UICONTROL 余白]**&#x200B;の設定を、必要に応じて変更します。 PDF フォーマットでのページのエクスポートのみ許可することもできます。 それには、「**[!UICONTROL OpenOffice/Microsoft Excel エクスポートを有効化]**」オプションのチェックを外します。

![](assets/s_ncs_advuser_report_wizard_021.png)

### Microsoft Excel にエクスポート {#exporting-into-microsoft-excel}

Excel にエクスポートするように設計された&#x200B;**[!UICONTROL グループ化されたリスト]**&#x200B;タイプのレポートの場合は、次のレコメンデーションと制限事項が当てはまります。

* これらのレポートには空行を含めないでください。

  ![](assets/export_limitations_remove_empty_line.png)

* リストの凡例は非表示にしてください。

  ![](assets/export_limitations_hide_label.png)

* レポートでは、セルレベルで定義した特定の書式設定を使用する必要はありません。 **[!UICONTROL フォームのレンダリング]**&#x200B;を使用してテーブルのセルのフォーマットを定義するとよいでしょう。 **[!UICONTROL フォームのレンダリング]**&#x200B;には、**[!UICONTROL 管理／設定／フォームのレンダリング]**&#x200B;でアクセスできます。
* HTML コンテンツの挿入はお勧めしません。
* レポートに、テーブルやグラフなどのタイプの要素が複数含まれている場合、それらは 1 つずつ順にエクスポートされます。
* セル内で強制的に復帰改行させることができます。この設定は Excel でも保たれます。 詳しくは、[この節](creating-a-table.md#defining-cell-format)を参照してください。

### エクスポートの先送り {#postpone-the-export}

レポートのエクスポートを先送りして、例えば、非同期呼び出しを待つことができます。 それには、ページの初期化スクリプトに次のように入力します。

```
document.nl_waitBeforeRender = true;
```

エクスポートを有効にし、PDF への変換を開始するには、パラメーターのない **document.nl_renderToPdf()** 関数を使用します。

### メモリ割り当て {#memory-allocation}

ある種の大規模なレポートをエクスポートする際には、メモリ割り当てエラーが発生する可能性があります。

あるインスタンスでは、設定ファイル **serverConf.xml** で指定されている JavaScript の **maxMB**（ホストされたインスタンスの場合は **SKMS**）のデフォルト値は 64 MB に設定されています。 レポートのエクスポート中にメモリ不足エラーが発生した場合は、次のように、この数値を 512 MB に増やしてみることをお勧めします。

```
<javaScript maxMB="512" stackSizeKB="8"/>
```

変更内容を設定に適用するには、**nlserver** サービスを再起動する必要があります。

**serverConf.xml** ファイルについて詳しくは、[この節](https://experienceleague.adobe.com/en/docs/campaign-classic/using/monitoring-campaign-classic/production-procedures/configuration-principle){target="_blank"}を参照してください。

**nlserver** サービスについて詳しくは、[この節](https://experienceleague.adobe.com/en/docs/campaign-classic/using/monitoring-campaign-classic/production-procedures/administration){target="_blank"}を参照してください。

## レポートの印刷 {#printing-a-report}

レポートを印刷できます。それには、プリンターアイコンをクリックします。すると、ダイアログボックスが開きます。

印刷結果の見映えを良くするには、 Internet Explorer の印刷オプションを編集し、「**[!UICONTROL 背景の色とイメージを印刷する]**」を選択します。

![](assets/s_ncs_advuser_report_print_options.png)

## レポートアーカイブの作成 {#creating-report-archives}

レポートをアーカイブすることで、様々な期間でレポートの表示を作成して、例えば、一定期間にわたる統計を表示できます。

アーカイブを作成するには、該当するレポートを開き、適切なアイコンをクリックします。

![](assets/s_ncs_advuser_report_wizard_07.png)

既存のアーカイブを表示または非表示にするには、表示／非表示アイコンをクリックします。

![](assets/s_ncs_advuser_report_history_06.png)

アーカイブの日付が表示／非表示アイコンの下に表示されます。 目的のアーカイブをクリックすると、それが表示されます。

![](assets/s_ncs_advuser_report_history_04.png)

レポートアーカイブを削除できます。 それには、レポートが格納されている Adobe Campaign ノードに移動します。 「**[!UICONTROL 履歴]**」タブをクリックし、削除するアーカイブを選択して、「**[!UICONTROL 削除]**」をクリックします。

![](assets/s_ncs_advuser_report_history_01.png)
