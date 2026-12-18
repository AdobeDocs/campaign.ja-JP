---
title: Campaign インタラクションオファーの事前定義フィルター
description: 定義済みフィルターの作成方法を学ぶ
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 092262c7-768c-4e86-9b2b-c52516f6a030
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/XWkWbgrMASz-9FfrXC23tTwiw54oQH5U4iWM9fa2FDQ'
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
source-wordcount: '289'
ht-degree: 52%
---
# 定義済みフィルターの作成{#creating-pre-defined-filters}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、フィールド、演算子および値を選択して結果をプレビューすることにより、事前に定義されたフィルターを作成する方法を説明します。これにより、オファーの作成中に簡単に再利用できる実施要件ルールを定義できます。

>[!ENDSHADEBOX]

定義済みのフィルターを作成すると、オファーの作成時に簡単に再利用できるターゲット母集団の実施要件ルールを定義できます。 定義済みフィルターは各環境に固有で、オファーのパラメーターが考慮されます。

>[!NOTE]
>
>Adobe Campaignのweb UIは、特定のニーズに合わせて定義済みフィルターを簡単に管理およびカスタマイズできる、使いやすいインターフェイスを提供します。 1 回作成し、後で使用するために保存します。 Web UI 用の定義済みフィルターについて詳しくは、[Adobe Campaign web UI ドキュメント](https://experienceleague.adobe.com/ja/docs/campaign-web/v8/start/predefined-filters){target=_blank}を参照してください。


定義済みフィルターを作成するには、次の手順に従います。

1. **[!UICONTROL 管理]**&#x200B;フォルダーで「**[!UICONTROL 定義済みオファーフィルター]**」を選択します。

   ![&#x200B; オファー – 管理](assets/offer_filter_create_005.png)で定義済みオファーフィルターノードが選択されたデザインツリー

1. 「**[!UICONTROL 新規]**」をクリックします。

   ![新しいボタンがハイライト表示され、年齢フィルターがリスト表示された定義済みオファーフィルターリスト &#x200B;](assets/offer_filter_create_001.png)

1. 後でフィルターを識別できるように、ラベルを変更します。

   ![&#x200B; ラベル フィールドが電子メールチャネル &#x200B;](assets/offer_filter_create_002.png)に設定されたアプリケーションフィルターダイアログ

1. フィルター条件が関係するフィールドを選択します。

   ![受信者フィールドから選択した電子メールフィールドを含む式ダイアログをSelectします](assets/offer_filter_create_003.png)

1. 必要に応じて演算子と値を選択して、クエリを保存します。

   ![演算子がに設定されたメール式のフィルター条件が空ではありません](assets/offer_filter_create_004.png)

1. 「**[!UICONTROL プレビュー]**」をクリックし、フィルターの適用結果を表示します。

   フィルターに一致する受信者を一覧表示する電子メールチャネルフィルターの「![&#x200B; プレビュー」タブ &#x200B;](assets/offer_filter_create_006.png)
