---
title: Campaign と Adobe Experience Manager の操作
description: Campaign と Adobe Experience Manager の使い方を学ぶ
feature: Experience Manager Integration
role: Admin, User
level: Beginner
exl-id: e83893f7-a8be-48a3-a7a6-aced7b4d4f69
TQID: 'https://experienceleague.adobe.com/LM635Kjl7bucy1SMcEPuhCElUI7MNrO4B3fwo9fpyFQ'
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
subfeature_v2:
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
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
source-wordcount: '1097'
ht-degree: 65%
---
# Campaign と Adobe Experience Manager の操作 {#ac-aem}

>[!BEGINSHADEBOX]

**このページ：** Adobe Experience Manager as a Cloud Serviceを接続し、メール配信のコンテンツをAdobe Experience Managerで直接管理できるように、メール配信のコンテンツをインポートおよびアセットをインポートする方法について説明します。

>[!ENDSHADEBOX]

Adobe Campaign と Adobe Experience Manager の間の統合では、メール配信とフォームのコンテンツを Adobe Experience Manager で直接管理できます。

## Campaign Web ユーザーインターフェイスでのAdobe Experience Manager as a Cloud Serviceの使用 {#aem-cs-web-ui}

Campaign Web ユーザーインターフェイスを使用すると、Adobe Experience Manager as a Cloud Service環境を接続してコンテンツを一元化できます。 アセットとテンプレートに関する信頼できる唯一の情報源により、チャネルをまたいで電子メールの一貫性を維持し、ふたつのソリューション間でコンテンツが重複するのを防ぐことができます。

* **Assets**: Adobe Experience Manager Assetsでアセットを管理し、電子メールコンテンツで直接再利用します。 [詳細情報](https://experienceleague.adobe.com/ja/docs/campaign-web/v8/integrations/aem-assets){target="_blank"}
* **テンプレート**: Adobe Experience Manager as a Cloud Serviceで電子メールテンプレートを作成および承認してから、配信のコンテンツテンプレートとして使用します。 [詳細情報](https://experienceleague.adobe.com/ja/docs/campaign-web/v8/integrations/aem-content){target="_blank"}

この接続は、クライアントコンソールで設定された&#x200B;**[!UICONTROL AEM]**&#x200B;外部アカウントに依存しています。 [外部アカウント &#x200B;](../config/external-accounts.md)を参照してください。

## クライアントコンソールでのAdobe Experience Managerの使用 {#aem-console}

以下の節では、Campaign クライアントコンソールでの統合について説明します。

[このドキュメントの Adobe Experience Manager の詳細情報](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/campaignonpremise.html?lang=ja#aem-and-adobe-campaign-integration-workflow){target="_blank"}。


>[!NOTE]
>
>Managed Cloud Services ユーザーとして Adobe Experience Manager を Campaign と統合する場合は、[アドビにお問い合わせ](../start/campaign-faq-comprehensive.md#support)ください。

## Adobe Experience Manager からのコンテンツのインポート {#integrating-with-aem}

この統合を利用して、例えば、Adobe Experience Manager で作成したニュースレターを Adobe Campaign でメールキャンペーンの一部として使用できます。

**Adobe Experience Manager から：**

1. [!DNL Adobe Experience Manager] オーサーインスタンスに移動し、ページの左上隅にある「Adobe Experience」をクリックします。 メニューから「**[!UICONTROL Sites]**」を選択します。

   ![Adobe Experience Manager ナビゲーションメニューで「サイト」オプションが強調表示されている](assets/aem_authoring_1.png)

1. **[!UICONTROL キャンペーン／ブランド名（ここでは we.Shopping）／メインエリア／メール]**&#x200B;にアクセスします。

1. 「**[!UICONTROL 作成]**」をクリックし、ドロップダウンメニューから「**[!UICONTROL ページ]**」を選択します。

   ![作成メニューが開き、ページが選択されたAEM Sites電子メールフォルダー](assets/aem_authoring_2.png)

1. 「**[!UICONTROL Adobe Campaign メール]**」テンプレートを選択し、ニュースレターに名前を付けます。

1. ページが作成されたら、**[!UICONTROL ページ情報]**&#x200B;メニューにアクセスし、「**[!UICONTROL プロパティを開く]**」をクリックします。

   ![&#x200B; ページ情報メニューを開き、「プロパティを開く」がハイライト表示されたニュースレターページエディター](assets/aem_authoring_3.png)

1. Adobe Campaign のパーソナライゼーションフィールドなどのコンポーネントを追加してメールコンテンツをカスタマイズします。 詳しくは、[Adobe Experience Manager ドキュメント](https://experienceleague.adobe.com/docs/experience-manager-65/content/sites/authoring/aem-adobe-campaign/campaign.html?lang=ja#editing-email-content){target="_blank"}を参照してください。

1. メールの準備が整ったら、**[!UICONTROL ページ情報]**&#x200B;メニューに移動し、「**[!UICONTROL ワークフローを開始]**」をクリックします。

   ![&#x200B; ページ情報メニューを開き、「ワークフローを開始」がハイライト表示されたニュースレターページエディター](assets/aem_authoring_4.png)

1. 最初のドロップダウンから、ワークフローモデルとして「**[!UICONTROL Adobe Campaign を承認]**」を選択し、「**[!UICONTROL ワークフローを開始]**」をクリックします。

   ![&#x200B; ワークフローモデルとしてAdobe Campaignの承認を選択した状態でワークフローダイアログを開始](assets/aem_authoring_5.png)

1. ページの上部に `This page is subject to the workflow Approve for Adobe Campaign` という免責事項が表示されます。 免責事項の横にある「**[!UICONTROL 完了]**」をクリックしてレビューを確認し、「**[!UICONTROL OK]**」をクリックします。

1. もう一度「**[!UICONTROL 完了]**」をクリックし、**[!UICONTROL 次のステップ]**&#x200B;ドロップダウンで「**[!UICONTROL ニュースレターの承認]**」を選択します。

   ![次の手順リストと「OK」ボタンでニュースレターの承認が選択された作業項目を完了ダイアログ &#x200B;](assets/aem_authoring_6.png)

これでニュースレターが準備でき、Adobe Campaign で同期されました。

**Adobe Campaign から：**

1. 「**[!UICONTROL キャンペーン]**」タブで、「**[!UICONTROL 配信]**」、「**[!UICONTROL 作成]**」の順にクリックします。

1. **[!UICONTROL 配信テンプレート]**&#x200B;ドロップダウンメニューから「**[!UICONTROL AEM コンテンツでメール配信（mailAEMContent）]**」テンプレートを選択します。

   AEM コンテンツ（mailAEMContent）が選択されたメール配信を含む![&#x200B; キャンペーン配信テンプレートのリスト &#x200B;](assets/aem_authoring_7.png)

1. 配信に&#x200B;**[!UICONTROL ラベル]**&#x200B;を追加し、「**[!UICONTROL 続行]**」をクリックします。

1. 「**[!UICONTROL 同期]**」をクリックして、AEM 配信にアクセスします。

   このボタンがインターフェイスに表示されない場合は、「**[!UICONTROL プロパティ]**」ボタンに移動し、「**[!UICONTROL 詳細設定]**」タブにアクセスします。 「**[!UICONTROL コンテンツ編集モード]**」フィールドが **[!UICONTROL AEM]** に設定されていることを確認し、「**[!UICONTROL AEM アカウント]**」フィールドに AEM インスタンスの詳細を入力します。

   同期ボタンがハイライト表示された![Campaign メール配信ツールバー](assets/aem_authoring_8.png)

1. [!DNL Adobe Experience Manager] で以前に作成した AEM 配信を選択し、「**[!UICONTROL OK]**」をクリックして確認します。

   ![&#x200B; ニュースレター行が選択された承認済みAEM メールを一覧表示するAEM コンテンツダイアログとの同期](assets/aem_authoring_11.png)

1. AEM 配信に変更を行った場合は、「**[!UICONTROL コンテンツを更新]**」ボタンをクリックします。

   ![&#x200B; コンテンツを更新ボタンが強調表示され、同期解除ボタンが表示されたメール配信を同期しました](assets/aem_authoring_12.png)

1. Experience Manager と Campaign の間のリンクを削除するには、「**[!UICONTROL 非同期]**」をクリックします。

これで、メールをオーディエンスに送信する準備が整いました。

## Adobe Experience Manager Assets ライブラリからのアセットのインポート {#assets-library}

Adobe Campaign でメールまたはランディングページを編集中に、[!DNL Adobe Experience Manager Assets Library] からアセットを直接挿入することもできます。 この機能について詳しくは、[Adobe Experience Manager Assets ドキュメント](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html?lang=ja){target="_blank"}を参照してください。

**Adobe Experience Manager から：**

1. [!DNL Adobe Experience Manager] オーサーインスタンスに移動し、ページの左上隅にある「Adobe Experience」をクリックします。 メニューから&#x200B;**[!UICONTROL アセット]** `>` **[!UICONTROL ファイル]**&#x200B;を選択します。

   ![AEM Assetsのナビゲーションメニューで「ファイル」オプションが強調表示されている](assets/aem_assets_1.png)

1. 「**作成**」、「**ファイル**」の順にクリックして、アセットを **Adobe Experience Manager Assets ライブラリ**&#x200B;にインポートします。 詳しくは、[Adobe Experience Manager ドキュメント](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html?lang=ja#uploading-assets){target="_blank"}を参照してください。

   ![AEM Assets ファイル ビューで「作成」メニューが開き、アセットをアップロードするために「ファイル」が選択されている](assets/aem_assets_2.png)

1. 必要に応じてアセットの名前を変更し、「**アップロード**」を選択します。

アセットが **Adobe Experience Manager Assets ライブラリ**&#x200B;にアップロードされました。

**Adobe Campaign から：**

1. Adobe Campaign で、「**Campaign**」タブを参照し、「**配信**」をクリックし、既存の配信のリストの上にある「**作成**」ボタンをクリックして、新しい配信を作成します。

   「作成」ボタンがハイライト表示された「![&#x200B; キャンペーン配信」タブの「](assets/aem_assets_3.png)」リスト

1. **配信テンプレート**&#x200B;を選択して、配信に名前を付けます。

1. メッセージコンテンツを定義してパーソナライズします。 [詳細情報](../send/email.md)

1. **Adobe Experience Manager Assets ライブラリ**&#x200B;を使用するには、AEM 配信の&#x200B;**[!UICONTROL プロパティ]**&#x200B;にアクセスし、「**[!UICONTROL 詳細]**」タブを選択します。

   **AEM アカウント**&#x200B;を選択し、「**[!UICONTROL 上記の AEM インスタンスを共有アセットライブラリとして使用する]**」オプションを有効にします。

   ![配信プロパティ AEM アカウント セットと共有アセットライブラリ オプションが有効になっている「詳細」タブ &#x200B;](assets/aem_authoring_9.png)

1. **画像**&#x200B;アイコンから、**[!UICONTROL 共有アセットを選択]**&#x200B;メニューにアクセスします。

   共有アセットを選択がハイライト表示された![Campaign メールエディターの画像メニュー](assets/aem_assets_4.png)

1. 選択ウィンドウで、**Adobe xperience Manager Assets ライブラリ**&#x200B;から画像を選択し、「**選択**」をクリックします。

   ![jogging-newsletter.jpgが選択されたAEM Assets ライブラリファイルを一覧表示する共有アセットウィンドウ &#x200B;](assets/aem_assets_5.png) Select

アセットがメール配信にアップロードされました。 これで、ターゲットオーディエンスを指定し、配信を確認して、送信を続行できるようになります。
