---
title: Campaign と Adobe Analytics の操作
description: Campaign と Analytics の統合方法を学ぶ
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2114'
ht-degree: 72%
---
# Campaign と Adobe Analytics の操作 {#ac-aa}

>[!BEGINSHADEBOX]

**このページ：** Adobe Analyticsでレポートスイート、コンバージョン変数、成功イベント、分類セットを作成し、Campaign外部アカウントを設定して、メールキャンペーンの指標と属性をAdobe Analyticsに送信できるようにする方法を説明します。

>[!ENDSHADEBOX]

Adobe Analytics を設定して、Campaign と Analytics を統合できます。

この統合により、Adobe Campaign と Adobe Analytics は、**Web 分析コネクタ**&#x200B;アドオンを介してやり取りできるようになります。 この統合では、Adobe Campaign から配信された メールキャンペーンの指標と属性を Adobe Analytics に送信します。

>[!NOTE]
>
>Managed Cloud Services ユーザーとして、[Adobe](../start/campaign-faq-comprehensive.md#support)に連絡して、Campaignを[!DNL Adobe CX Enterprise]のサービスとソリューションに接続してください。 専用パッケージを使用して、Web 分析コネクタアドオンをお使いの環境にインストールする必要があります。

Adobe Analytics Connector を使用すると、Adobe Campaign はインターネットのオーディエンスを測定できます（Web 分析）。 Web 分析ツールを使用すると、Adobe Campaign は指標とキャンペーン属性を Analytics に転送できます。

各ツールの動作の概略は次のとおりです。

* **Adobe Analytics** は、Adobe Campaign で開始されたメールキャンペーンにマークを付けます。

* **Adobe Campaign** は、指標とキャンペーン属性をコネクタに送信します。コネクタは、それを web 分析ツールに転送します。


>[!CAUTION]
>
>Adobe Analytics Connector には、トランザクションメッセージ（Message Center）との互換性はありません。

Campaign と Analytics の接続を設定するには、次の操作を実行する必要があります。

1. [Adobe Analytics でのレポートスイートの作成](#report-suite-analytics)
1. [コンバージョン変数と成功イベントの設定](#configure-conversion-success)
1. [分類セットの作成](#create-classification-set)
1. [Adobe Campaign での外部アカウントの設定](#external-account-ac)

## Analytics レポートスイートの作成 {#report-suite-analytics}

[!DNL Adobe Analytics] で **[!UICONTROL レポートスイート]**&#x200B;を作成するには、次の手順に従います。

1. [!DNL Adobe Analytics] から&#x200B;**[!UICONTROL 「管理」タブ]**&#x200B;を選択し、「**[!UICONTROL すべての管理者]**」をクリックします。

   ![すべての管理者がハイライト表示されたAdobe Analytics管理者メニュー](assets/analytics_connnector_1.png)

1. 「**[!UICONTROL レポートスイート]**」をクリックします。

   レポートスイートリンクがハイライト表示されたAdobe Analyticsの![管理者ページ &#x200B;](assets/analytics_connnector_2.png)

1. **[!UICONTROL レポートスイートマネージャー]**&#x200B;ページで、「**[!UICONTROL 新規作成]**」、「**[!UICONTROL レポートスイート]**」の順にクリックします。

   **[!UICONTROL レポートスイート]**&#x200B;の作成に関する手順について詳しくは、[Adobe Analytics ドキュメント](https://experienceleague.adobe.com/ja/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}を参照してください。

   ![新しいメニューを作成するレポートスイートマネージャーが開き、レポートスイートオプション &#x200B;](assets/analytics_connnector_3.png)

1. テンプレートを選択します。

1. 次の情報を使用して、新しいレポートスイートを設定します。

   * **[!UICONTROL レポートスイート ID]**
   * **[!UICONTROL サイトのタイトル]**
   * **[!UICONTROL タイムゾーン]**
   * **[!UICONTROL ライブ化の日付]**
   * **[!UICONTROL 予想日別ページビュー数]**

   ![ID、サイトタイトル、タイムゾーン、公開日およびページビューを含む新しいレポートスイートフォームを設定](assets/analytics_connnector_4.png)

1. 設定が完了したら、「**[!UICONTROL レポートスイートを作成]**」をクリックします。

## コンバージョン変数と成功イベントの設定 {#configure-conversion-success}

**[!UICONTROL レポートスイート]**&#x200B;を作成した後、次のように&#x200B;**[!UICONTROL コンバージョン変数]**&#x200B;と&#x200B;**[!UICONTROL 成功イベント]**&#x200B;を設定する必要があります。

1. 以前に設定した&#x200B;**[!UICONTROL レポートスイート]**&#x200B;を選択します。

1. 「**[!UICONTROL 設定を編集]**」ボタンから、**[!UICONTROL コンバージョン]**／**[!UICONTROL コンバージョン変数]**&#x200B;を選択します。

   ![&#x200B; コンバージョン/コンバージョン変数がハイライト表示された設定メニューを編集](assets/analytics_connnector_5.png)

1. 「**[!UICONTROL 新規追加]**」をクリックし、メールキャンペーンの効果測定に必要な ID として、内部キャンペーン名（cid）および iNmsBroadlog（bid）テーブル ID を作成します。

   **[!UICONTROL コンバージョン変数]**&#x200B;の編集方法について詳しくは、この [Adobe Analytics ドキュメント](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html?lang=ja#admin-tools){target="_blank"}を参照してください。

   ![&#x200B; コンバージョン変数のリスト。eVar 5の名前付きCampaign IDとeVar 6の名前付きBroadlog ID](assets/analytics_connnector_6.png)

1. 終了したら「**[!UICONTROL 保存]**」をクリックします。

1. 次に、**[!UICONTROL 成功イベント]**&#x200B;を作成するには、「**[!UICONTROL 設定を編集]**」ボタンから&#x200B;**[!UICONTROL コンバージョン]**／**[!UICONTROL 成功イベント]**&#x200B;を選択します。

   ![&#x200B; コンバージョン/成功イベントがハイライト表示された設定メニューを編集](assets/analytics_connnector_7.png)

1. 「**[!UICONTROL 新規追加]**」をクリックして、次の&#x200B;**[!UICONTROL 成功イベント]**&#x200B;を設定します。

   * **[!UICONTROL クリック済み]**
   * **[!UICONTROL 開封済み]**
   * **[!UICONTROL ユーザーがクリック]**
   * **[!UICONTROL 処理済み]**
   * **[!UICONTROL スケジュール済み]**
   * **[!UICONTROL 送信済み]**
   * **[!UICONTROL バウンス数合計]**
   * **[!UICONTROL ユニーククリック数]**
   * **[!UICONTROL ユニーク開封数]**
   * **[!UICONTROL 購読解除済み]**

   **[!UICONTROL 成功イベント]**&#x200B;の設定方法について詳しくは、[Adobe Analytics ドキュメント](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html?lang=ja)を参照してください。

   イベント 7から16が有効になっている![&#x200B; カスタム成功イベントリスト：クリック済み、開封済み、送信済み、登録解除](assets/analytics_connnector_8.png)

1. 終了したら「**[!UICONTROL 保存]**」をクリックします。

## 分類セットの作成 {#create-classification-set}

Adobe Analytics 2.0 APIへの移行後は、Campaignで外部アカウントを設定する前に、Adobe Analyticsで&#x200B;**[!UICONTROL 分類セット]**&#x200B;を作成する必要もあります。 この分類セットは、作成したコンバージョン変数（内部キャンペーン名）をレポートスイートにリンクするので、次の手順で外部アカウントを設定する際に、Campaignが自動的に検出して使用できます。

分類セットを作成するには：

1. [!DNL Adobe Analytics] の上部のメニューバーから、**[!UICONTROL コンポーネント]**／**[!UICONTROL 分類セット]**&#x200B;を選択して、「**[!UICONTROL 新規]**」をクリックします。

   ![分類セットがハイライト表示されたAdobe Analytics コンポーネントメニュー](assets/analytics_connnector_16.png)

1. **[!UICONTROL 新しい分類セットを追加]**&#x200B;ダイアログで、次の操作を実行します。

   ![名前、プライマリタイプ、通知、レポートスイートのサブスクリプションを含む新しい分類セットダイアログを追加](assets/analytics_connnector_17.png)

   * 分類セットの&#x200B;**[!UICONTROL 名前]**&#x200B;を入力します。
   * **[!UICONTROL タイプ]**&#x200B;を&#x200B;**[!UICONTROL プライマリ]**&#x200B;に設定します。
   * **[!UICONTROL ジョブ通知]**&#x200B;で、分類セットジョブの成功または失敗に関する通知を受け取るユーザーを選択し、対応するメールアドレスを指定します。
   * **[!UICONTROL 購読]**&#x200B;で、レポートスイートと、前の手順で内部キャンペーン名用に作成したコンバージョン変数を選択します。

1. 「**[!UICONTROL 保存]**」をクリックします。

分類セットについて詳しくは、[Adobe Analytics ドキュメント](https://experienceleague.adobe.com/ja/docs/analytics/components/classifications/sets/create-set){target="_blank"}を参照してください。

レポートスイート、コンバージョン変数、成功イベント、分類セットを設定する場合は、Adobe Campaignで&#x200B;**[!UICONTROL 外部アカウント]**&#x200B;を設定する必要があります。

## Campaign 外部アカウントの設定 {#external-account-ac}

次に、Adobe Campaign で **[!UICONTROL Web 分析]**&#x200B;外部アカウントを設定して、2 つのソリューション間の同期を有効にしてください。

外部アカウントの設定時に&#x200B;**[!UICONTROL レポートスイート]**、**[!UICONTROL コンバージョン変数]**、**[!UICONTROL 成功イベント]**&#x200B;のいずれかが表示されない場合は、新しく作成したコンポーネントに対する権限が、ユーザーに関連付けられた&#x200B;**[!UICONTROL 製品プロファイル]**&#x200B;にないことをい意味します。

詳しくは、 [&#128279;](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html?lang=ja#product-profile-admins){target="_blank"}Adobe Analytics の製品プロファイルのページを参照してください。

1. Adobe Campaign エクスプローラーツリーの&#x200B;**[!UICONTROL 管理]**／**[!UICONTROL プラットフォーム]**／**[!UICONTROL 外部アカウント]**&#x200B;フォルダーに移動して、「**[!UICONTROL 新規]**」をクリックします。

   ![新しいボタンが表示されたCampaign エクスプローラーの外部アカウントリスト &#x200B;](assets/analytics_connnector_9.png)

1. ドロップダウンリストを使用して、**[!UICONTROL 統合]**&#x200B;ドロップダウンから「**[!UICONTROL Web 分析]**」タイプと「**[!UICONTROL Adobe Analytics]**」を選択します。

   ![Web Analyticsの種類とAdobe Analyticsとの統合を持つ新しい外部アカウント、リンクの設定](assets/analytics_connnector_10.png)

1. **[!UICONTROL 統合]**&#x200B;ドロップダウンの横にある「**[!UICONTROL 設定]**」をクリックします。

1. 「**[!UICONTROL Analytics 統合の設定]**」ウィンドウで、次の情報を提供し以前に作成したレポートスイートと外部アカウントをマッピングします。

   * **[!UICONTROL メール]**
   * **[!UICONTROL IMS Org]**
   * **[!UICONTROL Analytics の会社]**
   * **[!UICONTROL レポートスイート]**


1. 「**[!UICONTROL eVars]**」カテゴリから、[!DNL Adobe Analytics] で設定した 2 つの&#x200B;**[!UICONTROL コンバージョン変数]**&#x200B;をマッピングします。

   >[!NOTE]
   >
   >Campaign ID フィールドとBroadlog ID フィールドは、ランディングページのJavaScriptまたは処理ルールを通じて収集されます。 [処理ルールの詳細情報](https://experienceleague.adobe.com/ja/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![Adobe Analytics タブマッピングレポートスイート、eVarおよび成功イベントとの統合の設定](assets/analytics_connnector_11.png)

1. 「**[!UICONTROL イベント]**」カテゴリから、[!DNL Adobe Analytics] で設定した 10 個の&#x200B;**[!UICONTROL 成功イベント]**&#x200B;をマッピングします。

1. 終了したら「**[!UICONTROL 送信]**」をクリックします。 Adobe Campaign は、マッピングされた Analytics の&#x200B;**[!UICONTROL レポートスイート]**&#x200B;に、**[!UICONTROL データソース]**、**[!UICONTROL 計算指標]**、**[!UICONTROL リマーケティングセグメント]**&#x200B;および&#x200B;**[!UICONTROL 分類]**&#x200B;を作成します。

   [!DNL Adobe Analytics] とAdobe Campaign の同期が完了したら、ウィンドウを閉じます。

1. 設定は、「**[!UICONTROL Analytics 統合の設定]**」ウィンドウの「**[!UICONTROL データ設定]**」タブで確認できます。

   「**[!UICONTROL 同期]**」ボタンを使用すると、[!DNL Adobe Campaign] は [!DNL Adobe Analytics] で行った名前の変更を同期します。 [!DNL Adobe Analytics] でコンポーネントを削除すると、そのコンポーネントは [!DNL Adobe Campaign] で取り消し線が引かれるか、「**見つかりません**」というメッセージと共に表示されます。

   ![統合eVar、イベント、分類を一覧表示するデータ設定タブ、同期ボタン &#x200B;](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > このバージョンの Campaign v8 では、セグメントの追加や削除はできません。

1. 「**[!UICONTROL 外部アカウント]**」で、「**[!UICONTROL 式をエンリッチメントする...]**」リンクをクリックして URL 計算式を変更し、Web 分析ツールの統合情報（キャンペーン ID）とアクティビティをトラッキングする必要があるサイトのドメインを指定します。

   ![数式のエンリッチリンクが強調表示された外部アカウント &#x200B;](assets/analytics_connnector_13.png)

1. サイトのドメイン名を指定します。

   ![&#x200B; ドメイン フィールドを使用したトラッキング済みURL ダイアログの計算式のエンリッチメント &#x200B;](assets/analytics_connnector_14.png)

1. 「**[!UICONTROL 次へ]**」をクリックし、ドメイン名が保存されていることを確認します。

   ![数式オプションとトラッキングスクリプトをオーバーロードする計算式エディター](assets/analytics_connnector_15.png)

1. 必要に応じて、計算式をオーバーロードします。 これをおこなうには、チェックボックスをオンにして、ウィンドウ内で式を直接編集します。

   >[!IMPORTANT]
   >
   >この設定モードは、エキスパートユーザー向けに用意されているものです。この式にエラーがあった場合、メール配信が停止する可能性があります。

1. 「**[!UICONTROL 詳細設定]**」タブでは、より技術的な設定を設定または変更できます。

   * **[!UICONTROL 有効期間]**：テクニカルワークフローによってAdobe Campaignでweb イベントが復元されるまでの遅延（日数）を指定できます。 デフォルト：180 日。
   * **[!UICONTROL 永続性]**：すべてのweb イベント（購入など）がリマーケティングキャンペーンに関連付けられる期間を指定できます。 デフォルト：7日間。

>[!NOTE]
>
>複数のオーディエンス測定ツールを使用する場合は、外部アカウントの作成時に&#x200B;**[!UICONTROL パートナー]**&#x200B;ドロップダウンリストで「**[!UICONTROL その他]**」を選択できます。 配信プロパティの 1 つの外部アカウントのみを参照できます。そのため、トラッキングされる URL の式を調整する必要があります。調整するには、Adobe および使用される他のすべての測定ツールで想定されているパラメーターを追加します。

## Web 分析プロセスのテクニカルワークフロー {#technical-workflows-of-web-analytics-processes}

Adobe Campaign と Adobe Analytics 間のデータ交換は、バックグラウンドタスクとして実行されるテクニカルワークフローで処理されます。

このワークフローは、Campaign エクスプローラーツリーの&#x200B;**[!UICONTROL 管理]**／**[!UICONTROL プロダクション]**／**[!UICONTROL テクニカルワークフロー]**／**[!UICONTROL web 分析プロセス]**&#x200B;フォルダーにあります。

![Web Analyticsは、シグナル、差分の計算およびインジケーター送信の手順を含む技術的なワークフローを処理します](assets/webanalytics_workflows.png)

**[!UICONTROL 指標とキャンペーン属性の送信]** ワークフローを使用すると、Adobe Analytics Connectorを使用して、Adobe Campaignを介して[!DNL CX Enterprise]にメールキャンペーン指標を送信できます。 このワークフローは毎日午前 4 時にトリガーされ、データを Analysis に送信するには 24 時間かかります。

ワークフローは再起動しないでください。再起動すると、以前のデータがすべて再送され、Analytics の結果に歪みが生じる可能性があります。

含まれる指標は次のとおりです。

* **[!UICONTROL 配信するメッセージ]**（@toDeliver）
* **[!UICONTROL 処理済み]**（@processed）
* **[!UICONTROL 成功]**（@success）
* **[!UICONTROL オープン数合計]**（@totalRecipientOpen）
* **[!UICONTROL 開封した受信者]**（@recipientOpen）
* **[!UICONTROL クリックした受信者の合計数]**（@totalRecipientClick）
* **[!UICONTROL クリックした人]**（@personClick）
* **[!UICONTROL ユニーククリック数]**（@recipientClick）
* **[!UICONTROL オプトアウト]**（@optOut）
* **[!UICONTROL エラー]**（@error）

>[!NOTE]
>
>送信されたデータは、最後のスナップショットに基づくデルタであり、指標データの負の値につながる可能性があります。

送信される属性は次のとおりです。

* **[!UICONTROL 内部名]**（@internalName）
* **[!UICONTROL ラベル]**（@label）
* **[!UICONTROL ラベル]** (operation/@label)：**キャンペーン**&#x200B;パッケージがインストールされている場合のみ
* **[!UICONTROL 特性]** (operation/@nature)：**キャンペーン**&#x200B;パッケージがインストールされている場合のみ
* **[!UICONTROL タグ 1]** (webAnalytics/@tag1)
* **[!UICONTROL タグ 2]** (webAnalytics/@tag2)
* **[!UICONTROL タグ 3]** (webAnalytics/@tag3)
* **[!UICONTROL 連絡日]** (scheduling/@contactDate)

## 配信のトラッキング {#tracking-deliveries-in-adobe-campaign}

配信がAdobe Campaignによって送信された後、サイト上のアクティビティを[!DNL CX Enterprise]が追跡できるようにするには、配信プロパティで一致するコネクタを参照する必要があります。 それには、次の手順に従います。

1. トラッキングするキャンペーンの配信を開きます。

   ![配信プロパティ ボタンに矢印が表示されたキャンペーンワークフローでのメール配信](assets/webanalytics_delivery_properties_003.png)

1. 配信プロパティを開きます。
1. 「**[!UICONTROL Web 分析]**」タブに移動し、前に作成した外部アカウントを選択します。 「[Adobe Campaign での外部アカウントの設定](#external-account-ac)」を参照してください。

   Adobe Analyticsとの統合を示すWeb Analytics アカウントリストが表示された![配信プロパティ Web Analytics タブ &#x200B;](assets/webanalytics_delivery_properties_002.png)

1. 配信を送信し、Adobe Analytics でレポートにアクセスできるようになりました。


## リマーケティングキャンペーンの作成 {#create-a-re-marketing-campaign}

リマーケティングキャンペーンを準備するには、リマーケティングタイプのキャンペーンに使用する配信テンプレートを作成します。 次に、リマーケティングキャンペーンを設定し、セグメントにリンクします。 セグメントごとに異なるリマーケティングキャンペーンが必要です。

Adobe Campaign で最初のキャンペーンでターゲットとした受信者の行動を分析し、セグメントの収集が終了すると、リマーケティングキャンペーンが自動的に開始されます。 買い物かごが放棄されたか、製品を表示しても購入に至らなかった場合、サイトのブラウジングが購入につながるように、対象の受信者に配信が送信されます。

Adobe Campaignには、パーソナライズされた配信テンプレートが用意されています。このテンプレートを利用するか、にもとづいてキャンペーンを準備できます。

1. **[!UICONTROL エクスプローラー]**&#x200B;で、Adobe Campaign ツリーの&#x200B;**[!UICONTROL リソース]**／**[!UICONTROL テンプレート]**／**[!UICONTROL 配信テンプレート]**&#x200B;フォルダーに移動します。
1. 「**[!UICONTROL メール配信（リマーケティング）]**」テンプレートまたは Adobe Campaign に用意されているリマーケティングテンプレートのサンプルを複製します。
1. ニーズに合わせてテンプレートをパーソナライズし、保存します。
1. 新しいキャンペーンを作成し、ドロップダウンリストから「**[!UICONTROL リマーケティングキャンペーン]**」テンプレートを選択します。
1. **[!UICONTROL 設定...]** リンクをクリックして、キャンペーンにリンクされたセグメントおよび配信テンプレートを指定します。
1. Analytics [外部アカウント](#external-account-ac)と関連するセグメントを選択します。
1. このリマーケティングキャンペーンに使用する配信テンプレートを選択し、「**[!UICONTROL 終了]**」をクリックしてウィンドウを閉じます。
1. 「**[!UICONTROL OK]**」をクリックしてキャンペーンウィンドウを閉じます。

**[!UICONTROL リマーケティングの効率]**&#x200B;レポートは、グローバルレポートページからアクセスします。 このレポートでは、Adobe Campaign のリマーケティングキャンペーン後における、買い物かご放棄数に対するコンバージョンされた連絡先（何かを購入したなど）数を表示できます。 週ごと、月ごとまたは Adobe Campaign と Adobe Analytics 間の同期開始以降のコンバージョン率が計算されます。

**関連トピック**

* [Campaign - Experience Cloud トリガーの統合](ac-triggers.md)
