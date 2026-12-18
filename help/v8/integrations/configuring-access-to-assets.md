---
product: campaign
title: Assets へのアクセスの設定
description: Assets へのアクセスの設定
feature: Asset Sharing
version: Campaign v8, Campaign Classic v7
audience: integrations
content-type: reference
topic-tags: asset-sharing
exl-id: f3897a40-b080-47e5-9e31-4d861c1bacd5
TQID: 'https://experienceleague.adobe.com/JU5h5wyP-DrlIlFFNClNinQYIcqvg13Z93bF4ykliB4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: 2e08b477-1993-5928-975d-5f4cabe8fbe0
    internal-label: Asset Sharing
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '588'
ht-degree: 90%
---
# Assets へのアクセスの設定 {#configuring-access-to-assets}

>[!BEGINSHADEBOX]

**このページでは、** Adobe Experience Cloud パッケージとの統合をインストールし、Adobe Experience Cloud ライブラリから画像を挿入できるようにAdobe Experience Cloud外部アカウントを設定する方法と、AEM Assetsを設定する方法について説明します。

>[!ENDSHADEBOX]

この節では、Assets または Adobe Experience Manager Assets（AEM Assets）ライブラリとの統合機能で使用するために必要な Adobe Campaign の設定手順を説明します。

>[!CAUTION]
>
>これらの統合は同時におこないます。 次の情報をよく読んでから設定をおこなってください。

* **Experience Cloud Assets** との統合：この統合により、Adobe Experience Cloud ライブラリから画像を挿入できます。 この統合は、Adobe Campaign に **[!UICONTROL Adobe Experience Cloud との統合]**&#x200B;ビルトインのパッケージをインストールすることで設定する必要があります。
* **AEM Assets** との統合：この統合により、Adobe Experience Manager Assets ライブラリから画像を挿入できるようになります。 この統合は、Adobe Campaign に **[!UICONTROL AEM 統合]**&#x200B;ビルトインのパッケージをインストールすることで設定する必要があります。 この統合は、Adobe Experience Manager 6.4 以降では使用できなくなりました。

>[!NOTE]
>
>2 つのパッケージ（**[!UICONTROL AEM 統合]**&#x200B;および **[!UICONTROL Adobe Marketing Experience との統合]**）がインストールされている場合は、Adobe Experience Cloud ライブラリで使用可能なアセットだけを使用できます。

## Experience Cloud Assets との統合 {#integrating-with-experience-cloud-assets}

Adobe Campaign と Experience Cloud Assets 間の統合を使用するには、次が必要です。

* Adobe Experience Cloud 組織
* Adobe IMS 認証モードが有効であること

Adobe Campaign と Adobe Experience Cloud の間の接続を有効化するには、IMS（Adobe ID 接続サービス）を介して接続を設定します。 この設定について詳しくは、[Adobe IDを使用したCampaignへの接続](../start/connect.md) ドキュメントを参照してください。 設定時には以下をおこないます。

* **[!UICONTROL Adobe Experience Cloud との統合]**&#x200B;パッケージのインストール
* Adobe Experience Cloud 外部アカウントの設定

>[!NOTE]
>
>この統合に関連する機能は、IMS から Adobe ID を使用して接続するユーザーだけが使用できます。

## AEM Assets との統合 {#integrating-with-aem-assets}


>[!CAUTION]
>
>この機能は、Adobe Experience Manager 6.4 以降では廃止されています。 [詳細情報](https://experienceleague.adobe.com/docs/experience-manager-64/release-notes/deprecated-removed-features.html?lang=ja#removed-features)

AEM Assets と Adobe Campaign を統合するには、まず Adobe Experience Manager と Adobe Campaign 間の統合を設定する必要があります。 この設定には、主に次のことが必要になります。

* **[!UICONTROL AEM 統合]**&#x200B;のビルトインパッケージのインストール
* Adobe Experience Manager に特有の外部アカウントの設定

Adobe Campaign と Adobe Experience Manager を統合する方法については、[詳細ドキュメント](../connect/ac-aem.md)を参照してください。

この統合を設定した後は、AEM Assets ライブラリを使用する新しい配信テンプレートを Adobe Campaign で設定できます。 これをおこなうには、以下の手順に従います。

1. 新しい配信テンプレートを作成するか、既存の配信テンプレートを複製します。 詳しくは、[Campaign v8 ドキュメント](../send/create-templates.md)を参照してください。
1. このテンプレートの&#x200B;**プロパティ**&#x200B;を編集します。
1. 「**[!UICONTROL 詳細設定]**」タブで、「**[!UICONTROL コンテンツ編集モード]**」を「**DCE**」に設定します。
1. AEM Assets ライブラリへのアクセスに使用する必要がある外部の **[!UICONTROL AEM アカウント]**&#x200B;を選択します。

   ![](assets/dam_aem_assets1.png)

このテンプレートに基づいて配信コンテンツに画像を挿入する場合、「**[!UICONTROL 共有アセットを選択]**」オプションを使用して AEM Assets ライブラリの画像を参照できます。 詳しくは、[この節](../connect/ac-aem.md#assets-library)を参照してください。

>[!NOTE]
>
>**[!UICONTROL Adobe Experience Cloud との統合]**&#x200B;パッケージも Adobe Campaign インスタンスにインストールされている場合、Adobe Experience Cloud ライブラリで使用可能なアセットだけを使用することができます。 AEM Assets ライブラリのアセットにもアクセスするには、AEM Assets と Adobe Experience Cloud を同期する必要があります。 AEM Assets 内のアセットも、Adobe Experience Cloud ライブラリで使用可能になります。 その場合、特定の配信テンプレートを作成する必要はありません。
