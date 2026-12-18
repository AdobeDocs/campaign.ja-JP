---
product: campaign
title: 条件付きコンテンツの定義
description: 条件付きコンテンツの定義
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: efee50f7-d917-4c71-add2-116c4b8f7013
TQID: 'https://experienceleague.adobe.com/LSZh-7Q3HKx0rIWHJRRvMo4q-HWSxrK38QCV7Sz-LT0'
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
source-wordcount: '331'
ht-degree: 88%
---
# 条件付きコンテンツの定義{#defining-a-conditional-content}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、レポート項目の表示条件を設定し、テスト アクティビティを使用してページの順序を変更して、条件に応じて表示される項目とページを制御する方法を説明します。

>[!ENDSHADEBOX]

レポートの特定の項目やページの表示に条件を付けることができます。

特定の項目を条件付きにするには、それらの項目の表示設定を調整します。 詳しくは、[項目表示の条件付け](#conditioning-item-display)を参照してください。

1 つまたは複数のページの表示を条件付きにするには、**[!UICONTROL テスト]**&#x200B;タイプのアクティビティを使用します。 詳しくは、[ページ表示の条件付け](#conditioning-page-display)を参照してください。

## 項目表示の条件付け {#conditioning-item-display}

レポートの一部分の表示を条件付きにするには、その項目の表示条件を定義する必要があります。それらの条件が満たされない場合、その項目は表示されません。

表示条件は、オペレーターの状況や、レポートページで選択または入力された項目によって異なる場合があります。

ページ上の項目の条件付き表示を示す例について詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-forms/form-rendering#defining-fields-conditional-display){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

次の例では、表示条件は言語に依存します。

![](assets/reporting_display_condition.png)

## ページ表示の条件付け {#conditioning-page-display}

レポートのチャートで、**[!UICONTROL テスト]**&#x200B;アクティビティを使用すると、1 つまたは複数の条件に応じて、ページの順序を変更できます。

このアクティビティの動作の仕組みは次のとおりです。

1. チャートに&#x200B;**[!UICONTROL テスト]**&#x200B;アクティビティを追加し、それを編集します。
1. 「**[!UICONTROL 追加]**」ボタンをクリックして、考えられる様々なケースを作成します。

   ![](assets/reporting_test_sample.png)

   これらのケースごとに、出力トランジションが&#x200B;**[!UICONTROL テスト]**&#x200B;アクティビティに追加されます。

   ![](assets/reporting_test_transitions.png)

1. 「**[!UICONTROL デフォルト分岐を有効化]**」オプションを選択すると、設定した条件のどれも満たされない場合のトランジションを追加できます。

   詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-forms/defining-web-forms-page-sequencing#conditional-page-display){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

チャートの先頭に&#x200B;**[!UICONTROL テスト]**&#x200B;アクティビティを配置して、例えばコンテキストやオペレータープロファイルによって表示を条件付けることができます。
