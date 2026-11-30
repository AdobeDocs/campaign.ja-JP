---
title: 個人情報の販売のオプトアウト（CCPA）
description: Adobe Campaignで個人データの取り扱いに対するオプトアウトを保存および追跡する方法について説明します
feature: Privacy
role: Admin
level: Beginner
exl-id: 8e308a9f-14a4-4a25-9fd0-8d4bdbcf74ce
version: Campaign v8, Campaign Classic v7
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
subfeature_v2:
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 328a684d48416caff692ff4348b3fda82a7a3e4a
workflow-type: tm+mt
source-wordcount: '746'
ht-degree: 81%
---
# 個人情報の販売のオプトアウト（CCPA） {#sale-of-personal-information-ccpa}



**カリフォルニア州消費者プライバシー法**（CCPA）は、カリフォルニア州民に個人情報に関する新しい権利を提供し、カリフォルニア州でビジネスをおこなう特定の事業者に対してデータ保護の責任を課します。

アクセスリクエストおよび削除リクエストの設定および使用方法は、GDPR と CCPA で共通です。 この節では、CCPA に固有の個人データ販売のオプトアウトについて説明します。

Adobe Campaign が提供する[同意管理](../config/security.md#consent)ツールに加えて、消費者が個人情報の販売をオプトアウトしたかどうかをトラッキングすることもできます。

コンタクト先は、自分の個人情報が第三者に販売されることを禁止するかどうかを、システムを通じて決定することができます。 Adobe Campaign では、この情報を保存してトラッキングできます。

これをおこなうには、プロファイルテーブルを拡張して、「**[!UICONTROL CCPA のオプトアウト]**」フィールドを追加する必要があります。

>[!IMPORTANT]
>
>データ主体のリクエストを受け取り、CCPA のリクエスト日を追跡するのは、データ管理者の責任です。 アドビはテクノロジープロバイダーとして、オプトアウトの方法を提供するだけです。 データ管理者としての役割について詳しくは、[個人データとペルソナ &#x200B;](../config/security.md#personal-data)を参照してください。

## 前提条件 {#ccpa-prerequisite}

Adobe Campaignでこのフィールドを作成する必要があります。 この場合、**[!UICONTROL 受信者]**&#x200B;テーブルにブール値フィールドを追加します。 新しいフィールドが作成されると、Campaign API によって自動的にサポートされます。

また、カスタム受信者テーブルを使用する場合、この操作を実行する必要があります。

新しいフィールドの作成方法について詳しくは、[スキーマエディションのドキュメント](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/developer/schemas-forms/schemas){target="_blank"}を参照してください。

>[!IMPORTANT]
>
>スキーマの変更は機密性の高い操作であり、エキスパートユーザーのみが実行する必要があります。

1. **[!UICONTROL ツール]**／**[!UICONTROL 詳細設定]**／**[!UICONTROL 新しいフィールドを追加]**&#x200B;をクリックし、**[!UICONTROL 受信者]**&#x200B;を「**[!UICONTROL ドキュメントタイプ]**」として選択して、「**[!UICONTROL 次へ]**」をクリックします。 テーブルへのフィールドの追加について詳しくは、[&#x200B; インスタンスのカスタマイズ &#x200B;](../dev/customize.md)を参照してください。

   ![受信者がドキュメントタイプとして選択された新しいフィールドを追加ウィザード。](assets/privacy-ccpa-1.png)

1. 「**[!UICONTROL フィールドタイプ]**」で「**[!UICONTROL SQL フィールド]**」を選択します。 ラベルには、「**[!UICONTROL CCPA のオプトアウト]**」を使用します。 **[!UICONTROL 8 ビット整数（ブール値）]**&#x200B;タイプを選択して、一意の&#x200B;**[!UICONTROL 相対パス]**「@OPTOUTCCPA」を定義します。 「**[!UICONTROL 完了]**」をクリックします。

   CCPA ラベルのオプトアウトと@OPTOUTCCPAの相対パスを含む![&#x200B; フィールド作成画面。](assets/privacy-ccpa-2.png)

   これにより、**[!UICONTROL 受信者（cus）]**&#x200B;スキーマが拡張または作成されます。 フィールドが正しく追加されていることを確認するには、これをクリックします。

   CCPA フィールドの新しいオプトアウトを示す![受信者（cus） スキーマ。](assets/privacy-ccpa-3.png)

1. エクスプローラーの&#x200B;**[!UICONTROL 設定]**／**[!UICONTROL 入力フォーム]**&#x200B;ノードをクリックします。 **[!UICONTROL 受信者（nms）]**&#x200B;の「一般的なパッケージ」で、`<input>` 要素を追加して、xpath 値に、手順 2 で定義した相対パスを使用します。 フォームの識別について詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/developer/schemas-forms/forms){target="_blank"}を参照してください。

   ```
   <input  colspan="2" type="checkbox" xpath="@OPTOUTCCPA"/>
   ```

   ![CCPA フィールドのオプトアウトに入力要素が追加された受信者入力フォーム。](assets/privacy-ccpa-4.png)

1. 接続を解除し、再接続します。 次の節で説明する手順に従って、受信者の詳細でフィールドが使用可能であることを確認します。

## 使用状況 {#usage}

フィールドの値を入力し、データ販売に関する CCPA ガイドラインおよびルールに従うことは、データ管理者の責務です。

値はいくつかの方法で入力できます。

* Campaign のインターフェイスを使用した受信者の詳細の編集
* API の使用
* データインポートワークフローの使用

次に、オプトアウトしたプロファイルの個人情報を第三者に販売しないようにする必要があります。

1. オプトアウトステータスを変更するには、**[!UICONTROL プロファイルとターゲット]**／**[!UICONTROL 受信者]**&#x200B;で、受信者を選択します。 「**[!UICONTROL 一般]**」タブには、前の節で設定したフィールドが表示されます。

   ![受信者の詳細CCPAのオプトアウト フィールドを含む「一般」タブ。](assets/privacy-ccpa-5.png)

1. 受信者リストを設定して、オプトアウト列を表示します。 リストの設定方法については、[詳細なドキュメント](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/config/settings/ui-settings#customize-lists){target="_blank"}を参照してください。

   ![&#x200B; オプトアウト列が表示された受信者リストの設定。](assets/privacy-ccpa-6.png)

1. 列をクリックすると、オプトアウト情報に従って受信者を並べ替えることができます。 オプトアウトした受信者のみを表示するフィルターを作成することもできます。 フィルターについて詳しくは、[Campaign v8（コンソール）ドキュメント](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/audience/create-filters){target=_blank}を参照してください。


   ![受信者リストがオプトアウト列で並べ替えられました。](assets/privacy-ccpa-7.png)
