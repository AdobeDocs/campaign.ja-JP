---
product: campaign
title: 要素のレイアウト
description: 要素のレイアウト
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 79d5c901-905b-4a0e-adb9-91fd6acb186f
TQID: 'https://experienceleague.adobe.com/do7CqEaE2v7cdpI-mXZ2AQ6L4nsyDnEzEXdC-zHEcs4'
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
source-wordcount: '514'
ht-degree: 92%
---
# 要素のレイアウト{#element-layout}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、各ページのオプションを定義する方法、ヘッダーとフッターを追加する方法、およびテキストサブタブを使用して、レポートで使用するテキストを一元化し、それらの翻訳を管理する方法を説明します。

>[!ENDSHADEBOX]

[ここで](creating-a-chart.md#chart-types-and-variants)詳しく説明されている様々なグラフに加えて、表示を調整したり、レポートページに要素を追加したりできます。

コンテナを使用すると、ページの複数の要素をリンクし、それらのレイアウトを列やセルで設定できます。 その使用方法について詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-forms/defining-web-forms-layout#creating-containers){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

ツリーのルートでレポートのレイアウトを設定し、コンテナごとにそれをオーバーロードできます。 ページは列に並べ替えられます。 コンテナも列に並べ替えられます。 静的要素およびグラフィカル要素のみ、セルに並べ替えられます。

## 各ページのオプションの定義 {#defining-the-options-for-each-page}

レポートの各ページでオプションを使用できます。

「**[!UICONTROL 一般]**」タブでは、ページのタイトルを変更できるほか、凡例の位置やレポートページ間のナビゲーションを設定できます。

![](assets/s_ncs_advuser_report_wizard_022.png)

「**[!UICONTROL タイトル]**」フィールドでは、レポートページのヘッダーのレベルをパーソナライズできます。 ウィンドウのタイトルは、レポートの&#x200B;**[!UICONTROL プロパティ]**&#x200B;ウィンドウで設定できます。 詳しくは、[ヘッダーやフッターの追加](#adding-a-header-and-a-footer)を参照してください。

「**[!UICONTROL 表示設定]**」オプションでは、レポートページ内のコントロールキャプションの位置を選択したり、ページの列数を定義したりできます。 ページレイアウトについて詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-forms/defining-web-forms-layout#positioning-the-fields-on-the-page){target="_blank"}（Campaign v8 ドキュメント）の&#x200B;**項目のレイアウト**&#x200B;に関する節を参照してください。

「**[!UICONTROL ナビゲーション]**」セクションで様々オプションを選択すると、レポートページ間の移動を許可することができます。 「**[!UICONTROL 次のページを無効にする]**」オプションまたは「**[!UICONTROL 前のページに戻ることを許可しない]**」オプションを選択すると、「**[!UICONTROL 次のページ]**」ボタンまたは「**[!UICONTROL 前のページ]**」ボタンがレポートページに表示されなくなります。

## ヘッダーやフッターの追加 {#adding-a-header-and-a-footer}

レポートのプロパティウィンドウでは、レイアウト要素（ウィンドウのタイトルやヘッダーおよびフッターの HTML コンテンツなど）も定義できます。

プロパティウィンドウにアクセスするには、レポートの「**[!UICONTROL プロパティ]**」ボタンをクリックします。

![](assets/reporting_properties.png)

「**[!UICONTROL ページ]**」タブでは、表示をパーソナライズできます。

![](assets/s_ncs_advuser_report_properties_04.png)

このタブで設定したコンテンツは、すべてのレポートページに表示されます。

「**[!UICONTROL テキスト]**」サブタブでは、変数コンテンツを定義できます。レポートが複数の言語で使用されるように設計されている場合は、翻訳サイクルでこの変数コンテンツが考慮されます。

このサブタブでは、テキスト断片のリストを作成し、それらを識別子に関連付けることができます。

![](assets/s_ncs_advuser_report_properties_04a.png)

その後で、これらの識別子をレポートの HTML コンテンツに挿入します。

![](assets/s_ncs_advuser_report_properties_04b.png)

これらの識別子は、レポートが表示される際に、適切なコンテンツに自動的に置き換わります。

HTML テキストの場合と同様に、この動作モードによって、レポートで使用するテキストとその翻訳を一元管理できます。 このタブで作成したテキストは、Adobe Campaign の統合翻訳ツールで自動的に収集されます。
