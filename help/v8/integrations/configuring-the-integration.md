---
product: campaign
title: Adobe Experience Manager 統合の設定
description: Campaign と AEM の統合を設定する方法を説明します
feature: Experience Manager Integration
version: Campaign v8, Campaign Classic v7
audience: integrations
content-type: reference
exl-id: 54ee88b2-e646-4fb9-abec-957f0096f15f
TQID: 'https://experienceleague.adobe.com/9IREhm2ZwMGCGIMbTQYOpSA4PiLxoJOVPQty4WreUWY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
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
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '580'
ht-degree: 88%
---
# Campaign と AEM の統合の設定{#configuring-the-integration}

>[!BEGINSHADEBOX]

**このページでは、** AEM統合パッケージのインストール方法、外部アカウントの設定方法、AEM リソースのフィルタリング方法を説明します。これにより、Adobe Campaignで使用するように特別に設計されたExperience Manager コンテンツを取得できます。

>[!ENDSHADEBOX]

## Adobe Campaign での設定手順 {#configuring-in-adobe-campaign}

2 つのソリューションを同時に使用するには、相互接続を設定する必要があります。

次の手順に従って、Adobe Campaign での設定を開始します。

1. [Adobe Campaign への AEM 統合パッケージのインストール](#install-the-aem-integration-package-in-adobe-campaign)
1. [外部アカウントの設定](#configure-the-external-account)
1. [AEM リソースフィルターの設定](#configure-aem-resources-filtering)

パーソナライゼーションフィールドやパーソナライゼーションブロックの管理などの高度な設定については、 Adobe Experience Manager の[ドキュメント](https://helpx.adobe.com/jp/experience-manager/6-5/sites/administering/using/campaignonpremise.html)を参照してください。

### Adobe Campaign への AEM 統合パッケージのインストール {#install-the-aem-integration-package-in-adobe-campaign}

最初に **[!UICONTROL AEM 統合]**&#x200B;パッケージをインストールする必要があります。

1. Adobe Campaign インスタンスから、上部のツールバーにある「**[!UICONTROL ツール]**」を選択します。
1. **[!UICONTROL ツール／高度なツール／パッケージをインポート...]**&#x200B;を選択します。

   ![](assets/aem_config_1.png)

1. 「**[!UICONTROL 標準パッケージをインストール]**」を選択します。
1. 「**[!UICONTROL AEM 統合]**」チェックボックスをオンにし、「**[!UICONTROL 次へ]**」ボタンをクリックします。

   ![](assets/aem_config_2.png)

1. 次のウィンドウで、「**[!UICONTROL 開始]**」ボタンをクリックして、パッケージのインストールを開始します。 インストールが完了したら、ウィンドウを閉じます。

### AEM オペレーターのセキュリティゾーンの設定 {#configure-the-security-zone-for-aem-operator}

**[!UICONTROL AEM 統合]**&#x200B;パッケージは、Campaign に **[!UICONTROL aemserver]** オペレーターを設定します。 このオペレーターは、Adobe Experience Manager サーバーを Adobe Campaign に接続するために使用されます。

Adobe Experience Manager 経由で Adobe Campaign に接続するには、このオペレーターのセキュリティゾーンを設定する必要があります。

セキュリティゾーンを設定し、Adobe Experience Managerがログインとパスワードを使用してAdobeに接続できるようにするには、[Adobe Campaign カスタマーケア &#x200B;](https://helpx.adobe.com/jp/enterprise/using/support-for-experience-cloud.html)部門にお問い合わせください。 AEM専用のセキュリティゾーンを作成することをお勧めします。

### 外部アカウントの設定 {#configure-the-external-account}

**[!UICONTROL AEM 統合]**&#x200B;パッケージにより、Adobe Experience Cloud の外部アカウントが作成されました。 次は、そのアカウントを Adobe Experience Manager インスタンスに接続するように設定する必要があります。

AEM 外部アカウントを設定するには、次の手順に従います。

1. 「**[!UICONTROL エクスプローラー]**」ボタンをクリックします。

   ![](assets/aem_config_3.png)

1. **[!UICONTROL 管理／プラットフォーム／外部アカウント]**&#x200B;を選択します。
1. 「**[!UICONTROL 外部アカウント]**」の一覧から「**[!UICONTROL AEM インスタンス]**」を選択します。
1. AEM オーサーインスタンスの次のパラメーターを入力します。

   * **[!UICONTROL サーバー]**
   * **[!UICONTROL アカウント]**
   * **[!UICONTROL パスワード]**

   >[!NOTE]
   >
   >「**[!UICONTROL サーバー]**」のアドレスがスラッシュで終わっていないことを確認します。

   ![](assets/aem_config_4.png)

1. 「**[!UICONTROL 有効]**」ボックスをオンにします。
1. 「**[!UICONTROL 保存]**」ボタンをクリックします。

### AEM リソースフィルターの設定 {#configure-aem-resources-filtering}

**AEMResourceTypeFilter** オプションは、Adobe Campaign で使用できる Experience Manager リソースのタイプをフィルターするために使用します。 これにより、Adobe Campaign は、Adobe Campaign のみで使用するように特別に設計された Experience Manager コンテンツを取得することができます。

**[!UICONTROL AEMResourceTypeFilter]** オプションが設定されているかどうかを確認するには：

1. 「**[!UICONTROL エクスプローラー]**」ボタンをクリックします。
1. **[!UICONTROL 管理／プラットフォーム／オプション]**&#x200B;を選択します。
1. 「**[!UICONTROL オプション]**」の一覧から「**[!UICONTROL AEMResourceTypeFilter]**」を選択します。
1. 「**[!UICONTROL 値 (テキスト)]**」フィールドでは、パスが次のようになっている必要があります。

   ```
   mcm/campaign/components/newsletter,mcm/campaign/components/campaign_newsletterpage,mcm/neolane/components/newsletter
   ```

   また、場合によっては次のようになります。

   ```
   mcm/campaign/components/newsletter
   ```

   ![](assets/aem_config_5.png)

## Adobe Experience Manager での設定手順 {#configuring-in-adobe-experience-manager}

次の手順に従って、Adobe Experience Manager での設定を開始します。

1. AEM オーサリングインスタンスから AEM パブリッシュインスタンスにレプリケートするように&#x200B;**レプリケーション**&#x200B;を設定します。

   レプリケーションの設定方法については、Adobe Experience Manager の[ドキュメント](https://helpx.adobe.com/jp/experience-manager/6-5/sites/deploying/using/replication.html)を参照してください。

1. 専用の&#x200B;**クラウドサービス**&#x200B;を設定し、Adobe Experience Manager を Adobe Campaign に接続します。

   クラウドサービス経由で両方のソリューションを接続する方法については、Adobe Experience Manager の[ドキュメント](https://helpx.adobe.com/jp/experience-manager/6-5/sites/administering/using/campaignonpremise.html#ConfiguringAdobeExperienceManager)を参照してください。

1. **Externalizer サービス**&#x200B;を設定します。

   設定方法については、Adobe Experience Manager の[ドキュメント](https://helpx.adobe.com/jp/experience-manager/6-5/sites/developing/using/externalizer.html)を参照してください。
