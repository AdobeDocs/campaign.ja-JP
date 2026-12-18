---
title: Campaign インタラクションオファー
description: オファーの作成方法を学ぶ
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 4dc2008d-681c-4a79-8fc8-c270c9224ab9
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RcdMeKFZIeitseKyZb72sz6O1y7lhtwajxwAr5V9vLo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1183'
ht-degree: 70%
---
# オファーの作成

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、オファーの作成方法、実施期間とフィルターの設定方法、重みを割り当てて、エンジンが複数のオファーを決定し、そのコンテンツを定義し、プレビューできるようにする方法について説明します。

>[!ENDSHADEBOX]

オファーを作成するには、以下の手順に従います。

1. 「**[!UICONTROL キャンペーン]**」タブで「**[!UICONTROL オファー]**」リンクをクリックします。

1. 「**[!UICONTROL 作成]**」ボタンをクリックします。

1. ラベルを変更し、オファーが属するカテゴリを選択します。

1. 「**[!UICONTROL 保存]**」をクリックして、オファーを作成します。

   オファーが、プラットフォームで利用できるようになり、コンテンツを設定できるようになります。

## 実施要件の設定

「**[!UICONTROL 実施要件]**」タブを使用して、次の項目を定義できるようになりました。

* オファーの実施期間。 [詳細情報](#eligibility-period)
* オファーのターゲット母集団に対するフィルター。 [詳細情報](#filters-on-the-target)
* オファーの重み付け。 [詳細情報](#offer-weight)

### オファーの実施期間{#eligibility-period}

オファーの「**[!UICONTROL 実施要件]**」タブで、オファーの実施期間を定義します。 ドロップダウンリストを使用して、カレンダーの開始日と終了日を選択します。

![&#x200B; オファーの実施期間の開始日と終了日のドロップダウンカレンダーが表示された「実施要件」タブ。](assets/offer_eligibility_create_002.png)

この期間以外では、オファーは選択されません。 オファーカテゴリの実施要件となる日付も設定している場合は、より厳しい制限期間が適用されます。

### ターゲットでのフィルターの追加 {#filters-on-the-target}

オファーの「**[!UICONTROL 実施要件]**」タブで、オファーターゲットにフィルターを適用します。

フィルターを適用するには、「**[!UICONTROL クエリを編集]**」リンクをクリックし、適用するフィルターを選択します。

![Select ターゲティングフィルタリング条件ウィザード。実施要件タブの「クエリを編集」リンクから開きます。](assets/offer_eligibility_create_003.png)

定義済みのフィルターが既に作成されている場合は、それをユーザーフィルターのリストから選択できます。 [詳細情報](interaction-predefined-filters.md)

![&#x200B; ターゲティングウィザードのユーザーフィルターリスト。選択したフィルターが適用され、一致する受信者のプレビューが表示されます。](assets/offer_eligibility_create_004.png)

### オファーの重み付けの設定 {#offer-weight}

ターゲットが複数のオファーの実施要件を満たす場合のために、エンジンにどのオファーを選択させるかの条件を設定するには、オファーに重み付けを 1 つまたは複数割り当てます。 また、必要に応じてターゲットにフィルターを適用したり、重み付けを適用するオファースペースを制限したりすることもできます。 エンジンは、重み付けの小さいオファーよりも大きいオファーを優先して選択します。

同じオファーに複数の重み付けを設定できます。例えば、サブピリオド、特定のターゲット、またはオファースペースを区別できます。

例えば、コンタクト先の年齢が 18 歳から 25 歳までの場合、オファーでは重み付け A を適用し、25 歳を超える場合は重み付け B を適用できます。 または、夏の間ずっと有効なオファーについて、7 月には重み付け A を適用し、8 月には重み付け B を適用できます。

>[!NOTE]
>
>オファーに割り当てた重み付けの値を、そのオファーが属するカテゴリのパラメーターに従って一時的に修正させることもできます。 [詳細情報](interaction-offer-catalog.md#creating-offer-categories)

オファーの重み付けを作成するには、次の手順に従います。

1. オファーの「**[!UICONTROL 実施要件]**」タブで、「**[!UICONTROL 追加]**」をクリックします。

   ![実施要件タブで「追加」ボタンを押すと、重み付けダイアログが開き、オファーの重みが作成されます。](assets/offer_weight_create_001.png)

1. ラベルを変更し、重み付けを割り当てます。 デフォルト値は1です。

   ![調整セクションのラベル フィールドと重み値を含む重みダイアログ。](assets/offer_weight_create_006.png)

   >[!CAUTION]
   >
   >値を入力しない場合、重み付けは 0 になり、ターゲットがそのオファーの実施要件を満たすとは判断されなくなります。

1. 特定の期間を対象にして重み付けを適用するには、実施日を定義します。

   ![実施期間セクションで開始日と終了日が設定された重み付けダイアログ。](assets/offer_weight_create_002.png)

1. 必要に応じて、重み付けを特定のオファースペースに制限します。

   ![重み付けダイアログに、重み付けを制限できるスペースが一覧表示されているオファースペース ドロップダウンが表示されます。](assets/offer_weight_create_003.png)

1. ターゲットにフィルターを適用します。

   ターゲット上のフィルターでクエリを編集リンクがハイライト表示された![重み付けダイアログ。](assets/offer_weight_create_004.png)

1. 「**[!UICONTROL OK]**」をクリックして重み付けを保存します。

   ![新しいプレミアムの重みとその日付とフィルターを一覧表示する適格性タブの重みテーブル。](assets/offer_weight_create_005.png)

   >[!NOTE]
   >
   >選択されたオファーに関して、複数の重み付けの実施要件を満たすターゲットには、それらのうち最大の重み付けが適用されます。 オファーエンジンを呼び出す際、オファーが選択される回数はコンタクト先ごとに最大 1 回です。

### オファーの実施要件ルールの概要 {#a-summary-of-offer-eligibility-rules}

設定が完了すると、実施要件ルールの概要をオファーダッシュボードで利用できるようになります。

概要を表示するには、「**[!UICONTROL スケジュールおよび実施要件ルール]**」リンクをクリックします。

![&#x200B; スケジュールと実施要件ルールのリンクがハイライト表示されたオファーダッシュボード。](assets/offer_eligibility_create_005.png)

## オファーコンテンツの作成 {#creating-the-offer-content}

「**[!UICONTROL コンテンツ]**」タブでオファーの内容を定義します。

![&#x200B; タイトル、宛先URL、画像URL フィールド、HTML コンテンツエディターを含むオファーの「コンテンツ」タブ。](assets/offer_content_create_001.png)

1. オファーコンテンツの各種パラメーターに値を入力します。

   * **[!UICONTROL タイトル]**：オファーに表示させるタイトルを指定します。 警告：これは、「**[!UICONTROL 一般]**」タブで定義されるオファーのラベルとは異なります。
   * **[!UICONTROL 宛先 URL]**：オファーの URL を指定します。 「http://」または「https://」で始める必要があります。
   * **[!UICONTROL 画像 URL]**：オファーの画像を示す URL またはアクセスパスを指定します。
   * **[!UICONTROL HTML コンテンツ]**／**[!UICONTROL テキストコンテンツ]**：オファーの本文を、目的のタブに入力します。 トラッキングを生成するには、**[!UICONTROL HTML コンテンツ]**&#x200B;が、`<div>` タイプの要素に含めることができる HTML 要素で構成されている必要があります。 例えば、HTML ページの`<table>`要素の結果は次のようになります。

   ```xml
      <div> 
       <table>
        <tr>
         <th>Month</th>
         <th>Savings</th>   
        </tr>   
        <tr>    
         <td>January</td>
         <td>$100</td>   
        </tr> 
       </table> 
      </div>
   ```

   提案が承認されたときに[&#x200B; オファーのステータス &#x200B;](interaction-offer-spaces.md#configuring-the-status-when-the-proposition-is-accepted)で承認URLを定義する方法について説明します。

   ![&#x200B; コンテンツ タブにタイトル、宛先URL、画像URL、およびコンテンツ定義リンクが入力されています。](assets/offer_content_create_002.png)

   オファースペースの設定時に定義した必須フィールドを確認するには、「**[!UICONTROL コンテンツ定義]**」リンクをクリックして一覧を表示します。 [詳細情報](interaction-offer-spaces.md)

   ![&#x200B; コンテンツ定義ダイアログ リスト、各オファースペースに必要なコンテンツ フィールド。](assets/offer_content_create_003.png)

   この例では、オファーには、タイトル、画像、HTML コンテンツ、宛先 URL を含める必要があります。

## オファーのプレビュー {#previewing-the-offer}

オファーコンテンツを設定すると、そのオファーが受信者にどのように表示されるかをプレビューできるようになります。

手順は次のとおりです。

1. 「**[!UICONTROL プレビュー]**」タブをクリックします。

   ![&#x200B; オファーの「プレビュー」タブ。各オファースペースのプレビュー表示を一覧表示します。](assets/offer_preview_create_001.png)

1. 表示したいオファーの表示域を選択します。

   ![&#x200B; レンダリングされたオファーコンテンツを表示するために、電子メール/クライアント表現が展開されたプレビュータブが展開されました。](assets/offer_preview_create_002.png)

1. オファーコンテンツがパーソナライズされている場合、パーソナライゼーションを表示するオファーターゲットを選択します。

<!--
## Create a hypothesis on an offer {#creating-a-hypothesis-on-an-offer}

You can create hypotheses on your offer propositions. This lets you determine the impact of your offers on purchases carried out for the product concerned.

>[!NOTE]
>
>These hypotheses are carried out via Response Manager. Please check your license agreement.

Hypotheses carried out on an offer proposition are referenced in their **[!UICONTROL Measure]** tab.

Creating hypotheses is detailed in [this page](../../automation/response/about-response-manager.md).
-->

## オファーの承認と有効化{#approve-offers}

オファーを承認して有効化すると、**ライブ**&#x200B;環境で利用できるようになります。

詳しくは、[&#x200B; オファーコンテンツの承認](approving-and-activating-an-offer.md#approving-offer-content)を参照してください。

## オファープレゼンテーションの管理{#offer-presentation}

Campaign では、プレゼンテーションルールを使用してオファーの提案のフローを制御できます。 Campaign インタラクションに固有のこれらのルールを、「**タイポロジルール**」と呼びます。 タイポロジルールを利用すると、既に受信者に送信された提案の履歴に基づいてオファーを除外できます。 ルールは環境内で参照されます。

詳しくは、[&#x200B; オファープレゼンテーションの管理](managing-offer-presentation.md)を参照してください。

## オファーのシミュレーション

**シミュレーション**&#x200B;モジュールを使用すると、提案を受信者に送信する前に、カテゴリまたは環境に属するオファーの配布をテストできます。

シミュレーションでは、オファーやプレゼンテーションルールにあらかじめ適用されているコンテキストと実施要件ルールが考慮されます。 シミュレーションであればターゲットの受信者に影響を与えないので、実際にターゲットにオファーをおこなったり、過剰や過少に勧誘したりしなくても、オファーの提案をさまざまなバージョンでテストして調整できます。

オファーシミュレーションについて詳しくは、[&#x200B; オファーシミュレーションについて](about-offers-simulation.md)を参照してください。
