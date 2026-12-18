---
title: Campaign インタラクションでオファーを送信
description: オファーの送信方法を学ぶ
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: d39b1768-4c39-4d64-b9b6-d9c9424a2b0d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/K-eSL7fzZ0mPQgyumhnWSDBPbvkEml80n0aGrJWazd8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1684'
ht-degree: 76%
---
# オファーの送信{#send}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、配信にオファーを挿入する方法、カテゴリまたはテーマを選択して、エンジンのオファーの選択肢を絞り込む方法、およびエンリッチメント、オファーエンジン、およびセルアクティビティによるオファーをワークフローに表示する方法について説明します。

>[!ENDSHADEBOX]

オファーをオファーエンジンで選択するには、そのオファーを承認し、**Live**&#x200B;環境で利用できるようにする必要があります。 [詳細情報](interaction-offer.md#approve-offers)

アウトバウンドの通信チャネルを使用したオファーの提示は、ダイレクトメール、メールまたはモバイル配信を使用しておこなわれます。 トランザクションメッセージ（Message Center）で単一モードを使用することもできます。

## 配信へのオファーの挿入 {#offer-into-a-delivery}

オファーの提案を配信に挿入するには、次の手順に従います。

1. 配信ウィンドウで、**オファー**&#x200B;アイコンをクリックします。

   ![&#x200B; オファーボタンを使用したメール配信。空のオファースペース フィールドを使用してオファー管理ダイアログを開く](assets/offer_delivery_001.png)

1. オファー環境に合致するスペースを選択します。

   ![使用可能な電子メールオファースペースのリストを表示するオファー管理ダイアログのオファースペース ドロップダウン &#x200B;](assets/offer_delivery_002.png)

1. エンジンによるオファー選択を調整するには、提示するオファーが含まれるカテゴリを選択するか、1 つまたは複数のテーマを選択します。 制限のオーバーロードを避けるために、これらのフィールドは一度に 1 つのみ使用することをお勧めします。

   ![&#x200B; オファーカタログのカテゴリを一覧表示するカテゴリ ドロップダウンを含むオファー管理ダイアログ &#x200B;](assets/offer_delivery_003.png)

   ![&#x200B; テーマ フィールドが入力されたオファー管理ダイアログ &#x200B;](assets/offer_delivery_004.png)

1. 配信の本文に挿入するオファーの数を指定します。

   メッセージ フィールドあたりの提案数が2![&#128279;](assets/offer_delivery_005.png)に設定された オファー管理ダイアログ

1. 必要に応じて、「**[!UICONTROL 不適格な受信者を除外]**」オプションを選択します。 [詳細情報](#parameters-for-calling-offer-engine)

   ![対象外の受信者を除外オプションが選択されたオファー管理ダイアログ &#x200B;](assets/offer_delivery_006.png)

1. 必要に応じて「**[!UICONTROL 選択されているオファーがない場合は表示しない]**」オプションを選択します。 [詳細情報](#parameters-for-calling-offer-engine)

   「オファーが選択されていない場合は何も表示しない」オプションを含む![&#x200B; オファー管理ダイアログ &#x200B;](assets/offer_delivery_007.png)

1. 結合フィールドを使用して、プロパティを配信コンテンツに挿入します。 使用可能な提案の数は、エンジンの呼び出しがどのように設定されているかによって異なります。また、提案の順序は、オファーの優先度によって異なります。

   ![配信コンテンツメニューパス提案、提案2、レンダリング関数、HTML レンダリング &#x200B;](assets/offer_delivery_008.png)

1. コンテンツを完成させ、配信をテストして送信します。

   ![2つの提案を含むメール配信コンテンツには、スクリプトと「送信」ボタンが強調表示されています](assets/offer_delivery_010.png)


### オファーエンジンのパラメーター {#parameters-for-calling-offer-engine}

* **[!UICONTROL スペース]**：オファーエンジンを有効化するために選択する必要がある、オファー環境のスペース。
* **[!UICONTROL カテゴリ]**：オファーの分類先となる、特定のフォルダー。 カテゴリが指定されてない場合、テーマが選択されていない限り、その環境に含まれるすべてのオファーがオファーエンジンで考慮されます。
* **[!UICONTROL テーマ]**：カテゴリの上流で定義されたキーワード。 これらはフィルターとして機能し、カテゴリのセットで選択することで、提示されるオファーの数を調整できます。
* **[!UICONTROL 提案数]**：エンジンによって返される、配信の本文に挿入可能なオファーの数。 メッセージに挿入しない場合であっても、オファーは生成されますが、提示はされません。
* **[!UICONTROL 不適格な受信者を除外]**：このオプションを使用すると、実施要件を満たすオファーが十分にない受信者の除外を有効または無効にすることができます。 実施要件を満たす提案の数は、リクエストされた提案数よりも少ないことがあります。 このボックスをオンにすると、十分な提案が揃わない受信者が配信から除外されます。 オフにすると、そのような受信者は、除外はされませんが、リクエストされた数の提案を受け取ることはできません。
* **[!UICONTROL オファーが選択されていない場合は表示しない]**：このオプションを使用すると、提案のいずれか存在しない場合に、どのようにメッセージを処理するかを選択できます。 このボックスをオンにすると、見つからない提案の表示域が表示されず、その提案に関するコンテンツは、メッセージに表示されません。 このボックスをオフにすると、送信中にメッセージ自体がキャンセルされ、受信者は、すべてのメッセージを受信しなくなります。

## ワークフローでのオファーの送信{#offer-via-wf}

いくつかのワークフローアクティビティで、オファーの表示方法を定義できます。

* エンリッチメント
* オファーエンジン
* オファー（セル別）

### エンリッチメント {#enrichment}

**エンリッチメント**&#x200B;アクティビティを使用すると、配信の受信者へのオファーに、オファーやリンクを追加できます。[詳細情報](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/enrichment.html?lang=ja){target="_blank"}。

例えば、配信の前に受信者クエリ用のデータをエンリッチメントできます。

![結果トランジションによってリンクされたクエリ、エンリッチメント、およびダイレクトメール配信アクティビティを含むワークフロー](assets/int_enrichment_offer1.png)

オファー提案を指定するには、2 つの方法があります。

* オファーまたはオファーエンジン呼び出しを指定します。
* オファーへのリンクを参照します。

#### オファーまたはオファーエンジン呼び出しの指定 {#specifying-an-offer-or-a-call-to-the-offer-engine}

**クエリ**&#x200B;アクティビティを設定した後：

1. **エンリッチメント**&#x200B;アクティビティを追加して開きます。
1. 「**[!UICONTROL エンリッチメント]**」タブで、「**[!UICONTROL データを追加]**」を選択します。
1. 追加するデータタイプで「**[!UICONTROL オファーの提案]**」を選択します。

   ![&#x200B; オファー提案オプションを選択した追加データウィザード &#x200B;](assets/int_enrichment_offer2.png)

1. 追加される提案の識別子とラベルを指定します。
1. オファーの選択を指定します。 これには、次の 2 つのオプションを使用できます。

   * **[!UICONTROL カテゴリ内で最適なオファーを検索]**：このオプションをオンにする場合は、オファーエンジン呼び出しのパラメーター（オファースペース、カテゴリまたはテーマ、コンタクト日、保持するオファーの数）を指定します。 エンジンは、これらのパラメーターに基づいて、追加するオファーを自動的に計算します。 「**[!UICONTROL カテゴリ]**」フィールドと「**[!UICONTROL テーマ]**」フィールドは、両方同時には使用せず、どちらか一方のみ入力することをお勧めします。

     ![&#x200B; オファーの提案ステップを設定して、カテゴリ内の最適なオファーを検索し、スペース、カテゴリ、オファーを保持する](assets/int_enrichment_offer3.png)

   * **[!UICONTROL 事前定義済みオファー]**：このオプションをオンにする場合は、オファースペース、特定のオファーおよびコンタクト日を指定して、オファーエンジンを呼び出さずに、追加するオファーを直接設定します。

     ![&#x200B; オファー提案ステップが、スペースとオファーのフィールドを含む事前定義されたオファーに設定されています](assets/int_enrichment_offer4.png)

1. 次に、選択したチャネルに対応する配信アクティビティを設定します。 [詳細情報](#offer-into-a-delivery)

   >[!NOTE]
   >
   >プレビューできる提案の数は、配信で直接実行される設定ではなく、エンリッチメントアクティビティで実行される設定で決まります。

#### オファーへのリンクの参照 {#referencing-a-link-to-an-offer}

**エンリッチメント**&#x200B;アクティビティでは、オファーへのリンクを参照することもできます。

これを行うには、次の手順に従います。

1. アクティビティの「**[!UICONTROL エンリッチメント]**」タブで「**[!UICONTROL データを追加]**」を選択します。
1. 追加するデータのタイプを選択するウィンドウで、「**[!UICONTROL リンク]**」を選択します。
1. 設定するリンクのタイプとターゲットを選択します。 この場合、ターゲットはオファースキーマです。

   ![常にターゲットが使用可能で、マーケティングオファーのスキーマがターゲット &#x200B;](assets/int_enrichment_link1.png)であるリンクの定義ステップ

1. エンリッチメントアクティビティのインバウンドテーブルデータ（ここでは受信者テーブル）とオファーテーブルとの結合を指定します。 例えば、オファーコードを受信者にリンクできます。

   ![暗号化されたId ソース フィールドとターゲット コード フィールドに一致するリンク定義結合条件](assets/int_enrichment_link2.png)

1. 次に、選択したチャネルに対応する配信アクティビティを設定します。 [詳細情報](#offer-into-a-delivery)

   >[!NOTE]
   >
   >プレビューできる提案の数は、配信で実行した設定で決まります。

#### オファーのランキングと重み付けの保存 {#storing-offer-rankings-and-weights}

デフォルトでは、オファーの配信に「**エンリッチメント**」アクティビティを使用すると、オファーのランキングと重み付けが提案テーブルに格納されません。

>[!NOTE]
>
>「**[!UICONTROL オファーエンジン]**」アクティビティは、デフォルトではこの情報を格納しませんが、

次の方法でこの情報を保存することができます。

1. 「クエリ」アクティビティの後、配信アクティビティの前に配置された「エンリッチメント」アクティビティで、オファーエンジンの呼び出しを作成します。 [詳細情報](#specifying-an-offer-or-a-call-to-the-offer-engine)
1. アクティビティのメインウィンドウで「**[!UICONTROL 追加データを編集...]**」を選択します。

   「追加データを編集」リンクが強調表示され、提案データが一覧表示された![&#x200B; エンリッチメントアクティビティ &#x200B;](assets/ita_enrichment_rankweight_1.png)

1. ランキング用に「**[!UICONTROL @rank]**」列を追加し、オファーの重み付け用に「**[!UICONTROL @weight]**」列を追加します。

   ![Selectの追加列ダイアログ。提案の下に重みとランキングの出力列が追加されている](assets/ita_enrichment_rankweight_2.png)

1. 追加を確認し、ワークフローを保存します。

これで、オファーのランキングと重み付けが自動的に格納されるようになります。 この情報は、配信の「**[!UICONTROL オファー]**」タブに表示されます。

### オファーエンジン {#offer-engine}

「**[!UICONTROL オファーエンジン]**」アクティビティでも、配信の前にオファーエンジンの呼び出しを指定できます。

**オファーエンジン** アクティビティについて詳しくは、[このページ &#x200B;](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/offer-engine.html?lang=ja){target="_blank"}を参照してください。

このアクティビティは、**エンリッチメント**&#x200B;アクティビティと同じ原則でエンジン呼び出しによって作動します。つまり、配信前にエンジンで計算したオファーでインバウンド母集団のデータを強化します。

![&#x200B; クエリ、オファーエンジン、および結果遷移によってリンクされたダイレクトメール配信アクティビティを含むワークフロー](assets/int_offerengine_activity2.png)

**クエリ**&#x200B;アクティビティを設定した後：

1. 「**[!UICONTROL オファーエンジン]**」アクティビティを追加し、開きます。
1. オファーエンジンのパラメーターへの呼び出しを指定するには、使用可能な様々なフィールドに入力します（オファースペース、カテゴリまたはテーマ、連絡日、保持するオファーの数）。 エンジンは、これらのパラメーターに基づいて、追加するオファーを自動的に計算します。

   >[!CAUTION]
   >
   >このアクティビティを使用する場合、配信に使用されたオファーの提案のみが格納されます。

   ![&#x200B; オファースペース、オファーカテゴリ、計算する提案数](assets/int_offerengine_activity1.png)を含むオファーエンジンアクティビティ

1. 次に、選択したチャネルに対応する配信アクティビティを設定します。 [詳細情報](#inserting-an-offer-proposition-into-a-delivery)

### オファー（セル別） {#offers-by-cell}

「**[!UICONTROL オファー（セル別）]**」アクティビティでは、インバウンド母集団（例：クエリから）を複数のセグメントに分散させ、それらの各セグメントに提示するオファーを指定できます。

**セルごとのオファー** アクティビティについて詳しくは、[このページ &#x200B;](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/offers-by-cell.html?lang=ja){target="_blank"}を参照してください。

それには、次の手順に従います。

1. ターゲットの母集団を指定したら、「**[!UICONTROL オファー（セル別）]**」アクティビティを追加して、それを開きます。
1. 「**[!UICONTROL 一般]**」タブで、オファーを提示するオファースペースを選択します。
1. 「**[!UICONTROL セル]**」タブで「**[!UICONTROL 追加]**」ボタンをクリックして、別のサブセットを指定します。

   * 適用可能なフィルタリングおよび制限ルールを使用して、サブセットの母集団を指定します。
   * サブセットに提示するオファーを選択します。 利用できるオファーは、前の手順で選択したオファー環境で実施要件を満たすオファーです。

     ![電子メールオファースペースと、利用可能なオファーのリストを示すオファードロップダウンリストを含むサブセットアクティビティ &#x200B;](assets/int_offer_per_cell1.png)

1. 次に、選択したチャネルに対応する配信アクティビティを設定します。

<!--
## Delivering with delivery outlines {#delivering-with-delivery-outlines}

You can also present offers in a delivery using delivery outlines.

For more information on delivery outlines, refer to the Campaign - MRM guide.

1. Create a new campaign or access an existing campaign.
1. Access the delivery outlines via the campaign's **[!UICONTROL Edit]** > **[!UICONTROL Documents]** tab.
1. Add an outline then insert as many offers as you like into it by right-clicking on the outline and selecting **[!UICONTROL New]** > **[!UICONTROL Offer]**, then save the campaign.


1. Create a delivery whose delivery outlines you have access to (for example, a direct mail delivery).
1. When editing the delivery, click **[!UICONTROL Select a delivery outline]**.

   >[!NOTE]
   >
   >Depending on the type of delivery, this option can be found in the **[!UICONTROL Properties]** > **[!UICONTROL Advanced]** menu (for email deliveries for example).


1. Using the **[!UICONTROL Offers]** button, you can then configure the offer space as well as the number of offers to present in the delivery.


1. Add the propositions into the delivery body using the personalization fields (for more on this, refer to the [Inserting an offer proposition into a delivery](#inserting-an-offer-proposition-into-a-delivery) section), or in the case of a direct mail delivery, by editing the extraction file format.

   Propositions will be selected from the offers referenced in the delivery outline.

   >[!NOTE]
   >
   >Information regarding the offer rankings and weights is only saved in the proposition table if the offers are generated directly in the delivery.
-->
