---
product: campaign
title: レポートのプロパティ
description: レポートプロパティ設定の詳細
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: dfa9d329-1086-4f6d-9d03-df159cad5495
TQID: 'https://experienceleague.adobe.com/NAcXKBNoDJRopQf-QpqnFhwxFRvvScp7xShJotE0s1A'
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
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '518'
ht-degree: 90%
---
# レポートのプロパティ{#properties-of-the-report}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、一般的なプロパティの編集、アクセスの制御、レポートの翻訳、HTML レンダリングとエラーページのパーソナライズを行い、ニーズに合わせてレポートを設定する方法について説明します。

>[!ENDSHADEBOX]

必要に応じて、レポートを完全にパーソナライズしたり、設定したりできます。 それには、レポートのプロパティを編集します。 レポートのプロパティには、アクティビティ順序チャートの上にある「**[!UICONTROL プロパティ]**」ボタンをクリックしてアクセスします。

![](assets/s_ncs_advuser_report_properties_01.png)

一般的なプロパティについては、以下に説明します。 「**[!UICONTROL パラメーター]**」、「**[!UICONTROL 変数]**」、「**[!UICONTROL スクリプト]**」の各タブで設定される高度な機能については、[この節](advanced-functionalities.md)で説明します。

## 一般的なプロパティ {#overall-properties}

レポートプロパティの「**[!UICONTROL 一般]**」タブで、次に示す設定を編集できます。

* レポートのラベルと内部名。 「**[!UICONTROL 内部名]**」は、レポートの最終 URL に使用されます。 レポートの作成後は変更しないでください。

* レポート&#x200B;**フォルダー**&#x200B;はレポートの作成時に選択されます。 ベストプラクティスは、[ビルトインレポート](built-in-reports.md)と混在しないように、カスタムレポート専用のフォルダーを作成することです。

* **ストレージ**&#x200B;はレポートの作成時に選択されます。 レポートのデータテーブルを変更するには、「**[!UICONTROL ドキュメントタイプ]**」フィールドの右にある「**[!UICONTROL リンクを選択]**」アイコンをクリックします。

  ![](assets/s_ncs_advuser_report_properties_02.png)

* **アクセス制御**&#x200B;パラメーター。 これらの設定については、以下で説明します。

## レポートへのアクセスの制御 {#report-accessibility}

レポートは、Adobe Campaign コンソールまたは Web ブラウザーからアクセスできます。 その場合は、次に示すように、レポートへのアクセス制御の設定が必要になることがあります。

![](assets/s_ncs_advuser_report_properties_02b.png)

選択できるオプションは次のとおりです。

* **[!UICONTROL 匿名アクセス]**：このオプションでは、レポートへの無制限アクセスが可能になります。 ただし、操作はできません。

  「Web アプリ」テクニカルオペレーターの権限は、レポート要素を表示するために使用されます。 詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign-classic/using/getting-started/permissions/native/access-management-operators){target="_blank"}を参照してください。

* **[!UICONTROL アクセス制御]**：このオプションでは、Adobe Campaign オペレーターがログオン後にレポートにアクセスできるようになります。
* **[!UICONTROL 特定のアカウントを使用]**：このオプションでは、「**[!UICONTROL オペレーター]**」フィールドで選択したオペレーターの権限でレポートを実行できるようになります。

## レポートを翻訳 {#report-localization}

レポートの翻訳先の言語を設定できます。 それには、「**[!UICONTROL ローカライゼーション]**」タブをクリックします。

![](assets/s_ncs_advuser_report_properties_06.png)

編集言語は、書き込む際に使用する言語です。 言語を追加すると、レポート編集ページにサブタブが表示されます。

![](assets/s_ncs_advuser_report_properties_05a.png)

>[!NOTE]
>
>Campaign での web ページのローカライゼーションについて詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-forms/translating-a-web-form){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

## HTML レンダリングのパーソナライズ {#personalizing-html-rendering}

「**[!UICONTROL レンダリング]**」タブでは、ページのデータ表示モードをパーソナライズできます。 次の項目を選択できます。

* レポートでのナビゲーションタイプ（ボタンによるか、リンクによるか）。
* レポート要素のラベルのデフォルト位置。 この位置は、要素ごとにオーバーロードできます。
* レポートページの生成に使用されるテンプレートまたはテーマ。

![](assets/s_ncs_advuser_report_properties_08.png)

## エラーページのパーソナライズ {#personalizing-the-error-page}

「**[!UICONTROL エラーページ]**」タブでは、レポートの表示でエラーが発生した場合に出力されるメッセージを設定できます。

テキストを定義し、レポートのローカライゼーションを管理する特定の識別子にそれらのテキストをリンクできます。 詳しくは、[ヘッダーやフッターの追加](element-layout.md#adding-a-header-and-a-footer)を参照してください。

![](assets/s_ncs_advuser_report_properties_11.png)
