---
title: Campaign と Adobe Target の連携
description: Campaign と Adobe Target の連携方法について説明します
feature: Target Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 891a9a87-f3a4-405a-87ed-a7703be90a67
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/d5k2eJVXkyK0buudvJfqokZ5q9dPJhcDyiNcKImz-KE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 73%
---
# Campaign と Adobe Target の連携

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;受信者がメールを開いたときにコンテンツの動的バージョンを表示できるように、Adobe Targetから動的な画像を挿入し、リダイレクトオファーとオーディエンスを作成し、エクスペリエンスターゲティングアクティビティを構築する方法について説明します。

>[!ENDSHADEBOX]

Campaign と Target を接続すると、Adobe Target からのオファーを Adobe Campaign のメール配信に組み込むことができます。

この統合により、Adobe Campaign で送信したメールを受信者が開くと、Adobe Target を呼び出して動的なバージョンのコンテンツを表示する、というようなユースケースを実装することもできます。 この動的バージョンは、メールの作成時に事前に指定したルールに応じて自動生成されます。

>[!NOTE]
>* この統合では、静的画像のみをサポートします。 その他のタイプのコンテンツはパーソナライズできません。
>
>* Managed Cloud Services ユーザーとして Experience Cloudトリガーを Campaign に実装する場合は、[アドビにお問い合わせ](../start/campaign-faq-comprehensive.md#support)ください。

Adobe Target では、次の種類のデータを使用できます。

* Adobe Campaign データベースからのデータ
* Adobe Target で訪問者 ID にリンクされたセグメント。ただし、使用するデータが法的制限の対象とならない場合に限ります。
* Adobe Target のデータ。ユーザーエージェント、IP アドレス、位置情報データなど

## 動的コンテンツの挿入

次の例では、Adobe Target からの&#x200B;**動的なオファー**&#x200B;を Adobe Campaign のメールに統合する方法を説明します。

メッセージに含まれる画像が、受信者の国に応じて動的に変化するようなメッセージを作成します。 データは、各 mbox リクエストごとに、訪問者の IP アドレスに基づいて送信されます。

このメールでは、画像の 1 つが次のユーザーエクスペリエンスに従って動的に変化します。

* メールがフランスで開かれている。
* メールが米国で開かれている。
* どちらの条件にも該当しない場合、デフォルトの画像が表示される。

![電子メールのバリエーションをオーディエンス別に表示：デフォルトでは、飛行機、フランス語のエッフェル塔、アメリカの自由の女神像](assets/target_4.png)

Adobe CampaignとAdobe Targetでは、次の手順を実行する必要があります。

1. [メールへのダイナミックオファーの挿入](#inserting-dynamic-offer)
1. [リダイレクトオファーの作成](#create-redirect-offers)
1. [オーディエンスの作成](#audiences-target)
1. [「エクスペリエンスのターゲット設定」アクティビティの作成](#creating-targeting-activity)
1. [メッセージのプレビューと送信](#preview-send-email)

### メールへの動的なオファーの挿入 {#inserting-dynamic-offer}

Adobe Campaign で、メールのターゲットとコンテンツを定義します。 Adobe Target からの動的な画像を挿入できます。

それには、デフォルト画像の URL、場所名、Adobe Target に転送するフィールドを指定します。

Adobe Campaign では、2 通りの方法で Target からメールに動的イメージを挿入できます。

* デジタルコンテンツエディターを使用している場合は、既存の画像を選択して、ツールバーで&#x200B;**[!UICONTROL 挿入]**／**[!UICONTROL Adobe Target からの動的画像]**&#x200B;を選択します。

  ![画像ツールバーメニューでAdobe Targetが提供する動的な画像を含むデジタルコンテンツエディター](assets/target_5.png)

* 標準のエディターを使用している場合は、画像を挿入する場所にカーソルを移動し、パーソナライゼーションドロップダウンメニューから&#x200B;**[!UICONTROL 含める]**／**[!UICONTROL Adobe Target からの動的画像]**&#x200B;を選択します。

  ![&#x200B; パーソナライゼーションメニューで選択したAdobe Targetが提供する動的な画像を含める標準エディター](assets/target_12.png)

次に、画像のパラメーターを定義します。

* **[!UICONTROL デフォルト画像]**&#x200B;の URL は、条件を満たすものがない場合に表示される画像です。 アセットライブラリから画像を選択することもできます。
* **[!UICONTROL ターゲットの場所]**&#x200B;は、動的なオファーの場所の名前です。 この場所は、Adobe Target のアクティビティで選択する必要があります。
* **[!UICONTROL ランディングページ]**&#x200B;は、デフォルト画像からリダイレクトされて開くデフォルトのページです。 この URL は、デフォルト画像が最終的なメールに表示される場合にのみ適用されます。 これはオプションです。
* **[!UICONTROL 追加の決定パラメーター]**&#x200B;は、Adobe Target セグメントで定義されたフィールドとAdobe Campaign フィールドのマッピングを定義します。 使用する Adobe Campaign フィールドは、rawbox で指定されている必要があります。 この例では、「国」フィールドを追加しています。

Adobe Target の設定で Enterprise 権限を使用している場合は、対応するプロパティをこのフィールドに追加します。 Target Enterprise権限について詳しくは、[Adobe Target ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/target/using/administer/manage-users/enterprise/properties-overview#administer){target="_blank"}を参照してください。

![&#x200B; デフォルトの画像、ターゲットの場所、ランディングページ、決定パラメーターを含むAdobe Target ダイアログで提供される画像を挿入する](assets/target_13.png)

### リダイレクトオファーの作成 {#create-redirect-offers}

Adobe Target では、オファーのさまざまなバージョンを作成できます。 各ユーザーエクスペリエンスに応じて、リダイレクトオファーを作成し、表示される画像を指定できます。

ここでは、2 つのリダイレクトオファーが必要です。3 番目（デフォルト）のものは、Adobe Campaign で定義します。

1. Target Standard で新しいリダイレクトオファーを作成するには、「**[!UICONTROL コンテンツ]**」タブで「**[!UICONTROL コードオファー]**」をクリックします。

1. 「**[!UICONTROL 作成]**」、「**[!UICONTROL リダイレクトオファー]**」の順にクリックします。

   ![Adobe Targetの「オファー」タブ、「コードのオファー」で、「作成」メニューが開き、「オファーをリダイレクト」がハイライト表示されている](assets/target_9.png)

1. オファーの名前と画像の URL を入力します。

   ![Adobe Targetの「名前」フィールドがフランス語オーディエンスに設定され、「リダイレクト URL」フィールドが設定されたリダイレクトオファーフォームを作成](assets/target_6.png)

1. 残りのリダイレクトオファーについても同じ手順を繰り返します。 詳しくは、この[Adobe Target ドキュメント &#x200B;](https://experienceleague.adobe.com/docs/target/using/experiences/offers/offer-redirect.html?lang=ja#experiences){target="_blank"}を参照してください。

### オーディエンスの作成 {#audiences-target}

Adobe Target では、2 つのオーディエンスを作成する必要があります。オファーに訪問する人はそれらのオーディエンスに分類され、この分類ごとに、異なるコンテンツが配信されます。 オーディエンスごとに、オファーを表示できる人を定義するルールを追加します。

1. Target で新しいオーディエンスを作成するには、「**[!UICONTROL オーディエンス]**」タブで「**[!UICONTROL オーディエンスを作成]**」をクリックします。

   「オーディエンスを作成」ボタンが強調表示された![Adobe Target オーディエンス タブ &#x200B;](assets/audiences_1.png)

1. オーディエンスに名前を追加します。

   「オーディエンス名」フィールドと「ルールを追加」ボタンを含む![Adobe Targetの新しいオーディエンスダイアログ &#x200B;](assets/audiences_2.png)

1. 「**[!UICONTROL ルールを追加]**」をクリックして、カテゴリを選択します。 このルールでは、特定の条件を使用して訪問者をターゲティングしています。 条件を追加したり、他のカテゴリに新しいルールを作成したりしてルールを調整できます。

1. 残りのオーディエンスについても同じ手順を繰り返します。

### 「エクスペリエンスのターゲット設定」アクティビティの作成 {#creating-targeting-activity}

Adobe Target では、「エクスペリエンスのターゲット設定」アクティビティを作成し、様々なエクスペリエンスを定義して、対応するオファーに関連付ける必要があります。

まず、オーディエンスを定義する必要があります。

1. エクスペリエンスのターゲット設定アクティビティを作成するには、「**[!UICONTROL アクティビティ]**」タブで、「**[!UICONTROL アクティビティを作成]**」をクリックし、「**[!UICONTROL エクスペリエンスのターゲット設定]**」をクリックします。

   ![&#x200B; アクティビティを作成メニューが開き、エクスペリエンスのターゲット設定がハイライト表示された「](assets/target_10.png) Adobe Target アクティビティ」タブ

1. **[!UICONTROL Experience Composer]** として「**[!UICONTROL フォーム]**」を選択します。

1. 「**[!UICONTROL オーディエンスを変更]**」ボタンをクリックして、オーディエンスを選択します。

   ![すべての訪問者オーディエンスメニューで「オーディエンスを変更」を選択した新しいアクティビティエクスペリエンスステップ &#x200B;](assets/target_10_2.png)

1. 前の手順で作成したオーディエンスを選択します。

   ![すべての訪問者とその他のオーディエンスを含むオーディエンスライブラリを一覧表示するオーディエンスを選択ダイアログ &#x200B;](assets/target_10_3.png)

1. 「**[!UICONTROL エクスペリエンスのターゲット設定を追加]**」をクリックして、別のエクスペリエンスを作成します。

次に、各オーディエンスのコンテンツを追加します。

1. Adobe Campaign でダイナミックオファーを挿入する際に選択した場所名を選択します。

   ![Selectの場所リストでv_rawboxの場所が選択されたエクスペリエンスのターゲット設定アクティビティ &#x200B;](assets/target_15.png)

1. ドロップダウンボタンをクリックして、「**[!UICONTROL リダイレクトオファーを変更]**」を選択します。

   リダイレクトの変更オファーがハイライト表示されたアクティビティの![&#x200B; コンテンツメニュー](assets/target_content.png)

1. 前の手順で作成したリダイレクトオファーを選択します。

   ![Select リダイレクトのオファーダイアログ。フランスのオーディエンスオファーが選択され、「保存」ボタンが表示されている](assets/target_content_2.png)

1. 2 番目のエクスペリエンスについても同じ手順を繰り返します。

**[!UICONTROL ターゲット]**&#x200B;ウィンドウに、アクティビティの概要が表示されます。 必要に応じて、他のエクスペリエンスを追加できます。

![&#x200B; エクスペリエンスを追加したエクスペリエンス Aとしてのフランス人オーディエンスとエクスペリエンス Bとしてのアメリカ人オーディエンスを一覧表示するターゲットステップ &#x200B;](assets/target_experience.png)

**[!UICONTROL 目標と設定]**&#x200B;ウィンドウでは、優先度、目標、期間を設定して、アクティビティをパーソナライズできます。

「**[!UICONTROL レポート設定]**」セクションでは、アクションを選択し、目標達成を判別するためのパラメーターを編集できます。

目標の指標をコンバージョンに設定し、v6_rawbox![&#128279;](assets/target_experience_2.png)のmboxを表示した目標と設定ステップ

## メッセージのプレビューと送信 {#preview-send-email}

Adobe Campaign では、メールをプレビューして、様々な受信者でのレンダリングをテストできます。

作成される様々なエクスペリエンスに従って画像が変化することがわかります。

これで、Target からの動的なオファーを含んだメールを送信する準備が整いました。

![Adobe Targetがフランスのオーディエンスに提供したエッフェル塔の画像を示すMarie Dupontのメールのプレビュー](assets/target_20.png)
