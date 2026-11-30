---
title: Adobe Experience Cloud ソリューションを使用してオーディエンスを共有
description: Adobe Experience Cloud  ソリューションを使用してオーディエンスを共有する方法を学ぶ
feature: Audiences
role: User
level: Beginner
hide: true
exl-id: c4d30771-db5e-40be-8af6-50f0fab9f9af
TQID: 'https://experienceleague.adobe.com/Q7eY7lPXlHWEcaj-Hx4Bbqj-hwzMvrlxGGYeN5AxzRE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 7061094293c7c6c0d43219463dd81edf76a9e3fb
workflow-type: tm+mt
source-wordcount: '349'
ht-degree: 62%
---
# [!DNL Adobe CX Enterprise]個のソリューションでオーディエンスを共有{#shared-audiences}


>[!CAUTION]
>
>Adobe CX Enterprise製品とオーディエンスを共有するには、Adobe Identity Managementシステム（IMS）を導入する必要があります。 [Adobe IDとの連携について詳しく見る](connect.md)。

Adobe Campaignでは、Adobe CX Enterpriseのサービスを利用して、オーディエンスとセグメントを共有できます。 次の 2 つのオプションを使用できます。

* **オプション 1: Adobe Experience Platformのソースと宛先。** Adobe Experience Platform セグメントデータを Adobe Campaign に送信します。 この統合を実装するには、Real-Time Customer Data Platform（RTCDP）をCampaignに接続する必要があります。 [詳しくは、この節を参照してください](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=ja){target="_blank"}
* **オプション 2: Adobe People コアサービスまたはAdobe Audience Manager。** **Adobe Campaign**&#x200B;を&#x200B;**人のコアサービス**&#x200B;またはAdobe Audience Managerと統合します。 次のことが可能になります。

  * 様々な[!DNL CX Enterprise] ソリューションからAdobe Campaignに共有オーディエンス/セグメントを読み込みます。 オーディエンスは Adobe Campaign のリストを使用してインポートできます。
  * [!DNL CX Enterprise]個の共有オーディエンスの形式でリストを書き出します。 これらのオーディエンスは、使用する様々な[!DNL CX Enterprise] ソリューションで使用できます。 オーディエンスは、ワークフローでターゲティングした後、専用の&#x200B;**[!UICONTROL 共有オーディエンスの更新]**&#x200B;アクティビティを使用してエクスポートできます。

この統合では、2 つのタイプの Adobe Experience Cloud ID をサポートしています。

* **訪問者 ID**：このタイプの識別子は、Adobe Experience Cloud の訪問者を Adobe Campaign 受信者に紐付けします。
* **宣言済み ID**：このタイプの識別子は、すべてのタイプのデータを Adobe Campaign データベース内の要素に紐付けします。 Adobe Campaign では、事前定義された紐付けキーとして示されます。

  >[!NOTE]
  >
  > 宣言済み ID データソースも People コアサービス統合で使用できるようになりました。
  >
  >人物コアサービス統合を使用していて、Audience Manager 統合を追加する場合は、Adobe Audience Manager コンテキストでこの宣言済み ID データソースに移行する際に収集された ID 同期がすべて失われないように、Adobe Audience Manager コンサルタントの支援が必要です。

詳しくは、次を参照してください。

[Adobe Audience Manager ドキュメント](https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-16471.html?lang=ja){target="_blank"}

[Adobe Experience Cloud中央インターフェイスコンポーネントガイド](https://experienceleague.adobe.com/docs/core-services/interface/services/audiences/audience-library.html?lang=ja){target="_blank"}

