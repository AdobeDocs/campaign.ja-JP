---
product: campaign
title: レポートへのアクセスの設定
description: レポートへのアクセスの設定
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 1e5ab922-481c-4dce-a05e-a58408002e24
TQID: 'https://experienceleague.adobe.com/I1mGm11kQMgw-Iy-tbKBPGupVtiiCIT-SUzZVjoPwuM'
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
source-wordcount: '859'
ht-degree: 95%
---
# レポートへのアクセスの設定{#configuring-access-to-the-report}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;表示コンテキストとアクセス権限を設定し、レポートへのリンクを作成してプレビューし、公開して、他のオペレーターと共有し、使用可能なレポートのリストに表示できるようにする方法を説明します。

>[!ENDSHADEBOX]

## レポートの表示コンテキスト {#report-display-context}

「**[!UICONTROL 表示]**」タブを使用して、Adobe Campaign プラットフォームにおけるレポートの表示コンテキストを定義します。 レポートへのアクセスは、レポートの選択タイプ、表示条件、アクセス認証によって決まります。

### 選択タイプ {#selection-type}

レポートへのアクセスは、配信、受信者、受信者の選択など、特定のコンテキストまたはオファースペースに限定できます。このアクセスは、「**[!UICONTROL 表示]**」タブの「**[!UICONTROL 選択タイプ]**」セクションで設定されます。

![](assets/s_ncs_advuser_report_visibility_4.png)

* 「**[!UICONTROL 単一選択]**」：レポートは、特定のエンティティが選択されたときにのみアクセス可能です。
* 「**[!UICONTROL 複数選択]**」：レポートは、複数のエンティティが選択されたときにアクセスされます。
* **[!UICONTROL グローバル]**：レポートには、「**[!UICONTROL レポート]**」タブに表示される使用可能なレポートのリストからアクセスします。

### 表示順序 {#display-sequence}

「**[!UICONTROL 順序]**」フィールドでは、リストにおけるレポートの表示順序を指定する数値を入力できます。

デフォルトでは、レポートは関連度の順に表示されます。このフィールドに入力された値によって、関連度が最も高いもの（最大の入力値）から最も低いもの（最小の入力値）へとレポートを並べ替えることができます。

1 から 10 まで、0 から 100 まで、-10 から 10 までなど、必要に応じて、使用するスケールを選択できます。

### 表示条件 {#display-conditions}

クエリによって、レポートの表示に条件を付けることもできます。

![](assets/s_ncs_advuser_report_visibility_5.png)

次の例では、キャンペーンのメインチャネルがメールの場合に、レポートが表示されます。

![](assets/s_ncs_advuser_report_visibility_6.png)

つまり、キャンペーンのメインチャネルがダイレクトメールの場合、キャンペーンレポートではこのレポートは参照できません。

### アクセス認証 {#access-authorization}

レポートは、他のオペレーターと共有できます。

レポートにアクセスできるようにするには、「**[!UICONTROL 他のオペレーターと共有するレポート]**」オプションを選択します。 このオプションが選択されていない場合は、このレポートを作成したオペレーターのみ、このレポートにアクセスできます。

認証ウィンドウを通じて追加した特定のオペレーターやオペレーターグループと、レポートを共有することもできます。

![](assets/s_ncs_advuser_report_visibility_8.png)

### フィルターオプションの定義 {#defining-the-filtering-options}

「**[!UICONTROL レポート]**」タブには、プラットフォームで使用可能で、かつ接続したオペレーターからアクセスできるすべてのレポートが表示されます。

デフォルトでは、レポートは関連度の順に並べ替えられますが、他のタイプのフィルター（アルファベット順、年齢順など）を適用することもできます。

レポートカテゴリに基づいて表示をフィルターすることもできます。

![](assets/report_ovv_select_type.png)

レポートのカテゴリを定義するには、次に示すように、「**[!UICONTROL 表示]**」タブで、該当するカテゴリを選択します。

![](assets/report_select_category.png)

ここで新しいカテゴリを入力して、使用可能なカテゴリのリストに追加できます。 一致する列挙は自動的に更新されます。

## レポートへのリンクの作成 {#creating-a-link-to-a-report-}

ツリーの特定のノード（リスト、受信者、配信など）を通じてレポートにアクセスできるようにすることが可能です。それには、該当するレポートへのリンクを作成し、そのリンクを使用できるエンティティを指定するだけです。

一例として、レポートへのリンクを作成して、受信者リストを使用してそれにアクセスできるようにします。

1. 「**[!UICONTROL 新しいレポート]**」をクリックし、レポート作成アシスタントで「**[!UICONTROL 既存のレポートにリンクを作成]**」を選択します。

   ![](assets/s_ncs_advuser_report_wizard_link_01.png)

1. リンク先のレポートをドロップダウンリストから選択します。 この例では、**国別分類**&#x200B;レポートを選択します。

   ![](assets/s_ncs_advuser_report_wizard_link_02.png)

1. ラベルを入力し、スキーマを選択します。 この例では、受信者リストテーブルを選択します。

   ![](assets/s_ncs_advuser_report_wizard_link_03.png)

   つまり、レポートには、任意の受信者リストを通じてアクセスできるようになり、また、表示される統計は、選択したリストに含まれている受信者に関するものになります。

1. レポートを保存し表示します。
1. リンクキーを入力します。 この例では、「フォルダー」リンクの外部キーになります。

   ![](assets/s_ncs_advuser_report_wizard_link_04.png)

1. レポートをパブリッシュします。
1. 受信者リストの 1 つにアクセスし、「**[!UICONTROL レポート]**」リンクをクリックします。先ほど作成したレポートがアクセス可能です。

   ![](assets/s_ncs_advuser_report_wizard_link_05.png)

## レポートのプレビュー {#preview-of-the-report}

レポートをパブリッシュする前に、正しく表示されるかどうかを「**[!UICONTROL プレビュー]**」タブで確認します。

![](assets/s_ncs_advuser_report_preview_01.png)

レポートのプレビューを表示するには、「**[!UICONTROL グローバル]**」オプションか「**[!UICONTROL 選択]**」オプションを選択します。

これら 2 つのオプションのどちらかを、レポートの表示設定に基づいて選択します。 表示設定が「**[!UICONTROL グローバル]**」の場合は、プレビューオプションとして「**[!UICONTROL グローバル]**」を選択する必要があります。 表示設定が「**[!UICONTROL 単一選択]**」か「**[!UICONTROL 複数選択]**」の場合は、「**[!UICONTROL 選択]**」をプレビューオプションとして選択してくだい。

詳しくは、[レポートの表示コンテキスト](#report-display-context)を参照してください。

特定の設定では、エラーを制御できます。 レポートの URL には **_uuid** 設定が含まれています。 それに **&amp;_preview** 設定や **&amp;_debug** 設定を追加できます。

これらの設定について詳しくは、[Web フォーム](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-forms/about-web-forms){target="_blank"}（Campaign v8 ドキュメント）の章の **Web フォームプロパティの定義**&#x200B;の節を参照してください。

## レポートを公開 {#publishing-the-report}

レポートを他のオペレーターと共有したり、利用可能なレポートのリストにレポートを表示するには、レポートをパブリッシュする必要があります（[レポートの表示コンテキスト](#report-display-context)も参照してください）。 レポートを変更するたびに、この操作を再度実行する必要があります。

1. ツールバーで「**[!UICONTROL パブリッシュ]**」をクリックして、パブリッシュアシスタントを開きます。

   ![](assets/s_ncs_advuser_report_publish_01.png)

1. 「**[!UICONTROL 開始]**」をクリックして、パブリッシュします。

   ![](assets/s_ncs_advuser_report_publish_02.png)

1. **[!UICONTROL 拡大]**&#x200B;アイコンをクリックすると、レポートが Web ブラウザーで開かれます。
