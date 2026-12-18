---
title: Campaign インタラクション環境の操作
description: Campaign インタラクション用の環境を作成する方法を学ぶ
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 31f38870-1781-4185-9022-d4fd6a31c94a
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/SQgbIgxLE5Ef10i6wI07XBeEgBsTpxpMrFIMjgv5Lwo'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '557'
ht-degree: 77%
---
# 環境の操作{#work-with-environments}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、デザイン環境とライブ環境の仕組みと、匿名のインタラクション用の環境を作成して、この連絡先が識別されたかどうかに応じて、連絡先に異なるオファーを提供できるようにする方法について説明します。

>[!ENDSHADEBOX]

## ライブ／デザイン環境{#live-design-environments}

インタラクションは、次の 2 つのオファー環境を使用して運用されます。

* **[!UICONTROL デザイン環境]**：編集の対象となる、変更可能なオファーを含んだオファー環境。 これらのオファーは、承認サイクルを経ておらず、コンタクト先には配信されません。
* **[!UICONTROL ライブ環境]**：コンタクト先に提示される承認済みのオファーを含んだオファー環境。 この環境のオファーは、読み取り専用です。

デザインおよびライブのオファー環境を含む![&#x200B; エクスプローラーツリー。各オファースペースと管理フォルダーが含まれます。](assets/offer_environments_overview_001.png)

各&#x200B;**[!UICONTROL デザイン]**&#x200B;環境は、**[!UICONTROL ライブ]**&#x200B;環境にリンクされています。 オファーの作成が完了すると、そのコンテンツと実施要件ルールは、承認サイクルに進みます。 承認サイクルを完了したオファーは、**[!UICONTROL ライブ]**&#x200B;環境に自動的にデプロイされ、 その瞬間から、配信できるようになります。

デフォルトでは、Campaign には、1 つの&#x200B;**[!UICONTROL デザイン]**&#x200B;環境とそれにリンクされた 1 つの&#x200B;**[!UICONTROL ライブ]**&#x200B;環境が付属しています。 これらの環境は、[ビルトインの受信者テーブル](../dev/datamodel.md#ootb-profiles)をターゲットとするように事前に設定されています。

>[!NOTE]
>
>受信者テーブルをターゲットにするには、ターゲットマッピングアシスタントを使用して環境を作成する必要があります。 [詳細情報](#creating-an-offer-environment)。

![&#x200B; デザインタイプとそのリンクされたライブ環境フィールドがハイライト表示された「デザイン環境一般」タブ。](assets/offer_environments_overview_002.png)

配信責任者は、**[!UICONTROL ライブ]**&#x200B;環境のみを表示可能で、オファーを活用して配信できます。 オファーマネージャーは、**[!UICONTROL デザイン]**&#x200B;環境を表示および使用したり、**[!UICONTROL ライブ]**&#x200B;環境を表示したりできます。 [詳細情報](interaction-operators.md)

## 匿名インタラクション向け環境の作成{#create-an-offer-environment}

Campaign には、受信者テーブル（識別されたオファー）をターゲットにするための環境がデフォルトでビルトインされています。 インバウンドインタラクション用の web サイトにアクセスする匿名プロファイルなど、別のテーブルをターゲットにするには、設定を更新する必要があります。

以下の手順に従います。

1. **[!UICONTROL 管理]**／**[!UICONTROL Campaign 管理]**／**[!UICONTROL ターゲットマッピング]**&#x200B;を表示し、使用するターゲットマッピングを右クリックして、**[!UICONTROL アクション]**／**[!UICONTROL ターゲティングディメンションのオプションを変更]**&#x200B;を選択します。

   「アクション」メニューと「ターゲットディメンションのオプションを変更」が選択された![&#x200B; ターゲットマッピングリスト。](assets/offer_env_anonymous_001.png)

1. 「**[!UICONTROL 次へ]**」をクリックし、「**[!UICONTROL 提案のストレージスキーマを生成]**」オプションを選択して、「**[!UICONTROL 保存]**」をクリックします。

   提案のストレージスキーマを生成するウィザードの![拡張ステップが選択されました。](assets/offer_env_anonymous_002.png)

   >[!NOTE]
   >
   >オプションがが既にオンになっている場合は、一度オフにしてからもう一度オンにしてください。

1. Adobe Campaign は、以前に有効化したターゲットマッピングのターゲティング情報を使用して、**[!UICONTROL デザイン]**&#x200B;と&#x200B;**[!UICONTROL ライブ]**&#x200B;の 2 つの環境を作成します。 この環境には、ターゲティング情報があらかじめ設定されています。

**[!UICONTROL 訪問者]**&#x200B;マッピングを有効にした場合、環境の「**[!UICONTROL 一般]**」タブにある「**[!UICONTROL 受信する匿名インタラクション専用の環境]**」ボックスが自動的にオンになります。

このオプションを設定すると、（特に環境のオファースペースを設定する際の）匿名インタラクションに特有の機能を有効にできます。 また、「識別された」環境を「匿名」環境に切り替えることができるオプションを設定することもできます。

例えば、受信者環境のオファースペース（識別されたコンタクト先）と訪問者環境に合ったオファースペース（識別されていないコンタクト先）をリンクすると、 このようにして、コンタクト先が識別されているかどうかに応じて、異なるオファーがコンタクト先に提示されます。 詳しくは、[オファースペースの作成](interaction-offer-spaces.md)を参照してください。

![訪問者がデザインおよびライブ環境を行い、受信する匿名インタラクション専用のオプションをオンにします。](assets/offer_env_anonymous_003.png)

>[!NOTE]
>
>インバウンドチャネルでの匿名インタラクションについて詳しくは、[匿名インタラクション](anonymous-interactions.md)を参照してください。
