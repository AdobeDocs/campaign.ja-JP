---
title: Adobe Experience Platform でのオーディエンスとプロファイル属性の共有と同期
description: Adobe Experience Platform のオーディエンスとプロファイル属性を Campaign と同期する方法を説明します。
feature: Experience Platform Integration
role: Developer
level: Beginner
exl-id: 21cf5611-ccaa-4e83-8891-a1a2353515aa
TQID: 'https://experienceleague.adobe.com/sQgS-ig3-OfCLseGyqsbismNI-qqy1E2io6P17HZsUU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '682'
ht-degree: 73%
---
# Adobe Experience Platform でのオーディエンスの共有と同期 {#gs-ac-aep}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、Adobe Experience Platform オーディエンスをCampaignに送信する方法、配信とトラッキングのログをAdobe Experience Platformに送り返して分析する方法、およびプロファイル属性を同期して定期的に更新できるようにする方法について説明します。

>[!ENDSHADEBOX]

Adobe Campaign Managed Cloud Service の宛先とソースコネクターを使用すると、Adobe Campaign と Adobe Experience Platform をシームレスに統合できます。 この統合により、次のことができます。

* Adobe Experience PlatformオーディエンスをAdobe Campaignに送信し、配信ログとトラッキングログをAdobe Experience Platformに送り返して分析し，
* Adobe Experience Platform プロファイル属性を Adobe Campaign に取り込み、定期的に更新できるように同期プロセスを導入する

## Campaign への Adobe Experience Platform オーディエンスの送信 {#audiences}

Adobe Experience Platform オーディエンスを Adobe Campaign に送信し、配信ログとトラッキングログを返す主な手順を以下に示します。

* Adobe Campaign Managed Cloud Services **宛先接続**&#x200B;を使用すると、Experience Platform セグメントを Adobe Campaign に送信することができます。

  1. Adobe Experience Platform 宛先カタログにアクセスし、新しい **[!UICONTROL Adobe Campaign Managed Cloud Services]** 接続を作成します。
  1. 使用する Campaign インスタンスの詳細を指定し、同期タイプとして「**[!UICONTROL オーディエンスの同期]**」を選択します。

     ![Selectの同期タイプがAudience sync](assets/aep-audience-sync.png){width="800" align="center"}に設定された状態で、Experience Platformで新しい宛先ページを設定する

  1. Adobe Campaign に送信するセグメントを選択します。
  1. オーディエンスにエクスポートする属性を設定します。
  1. フローが設定されると、選択したオーディエンスを Adobe Campaign でのアクティベーションに使用できるようになります。

     同期されたセグメントとオーディエンスの詳細を示すAEP Audiences フォルダーの![Adobe Campaign コンソールのリスト &#x200B;](assets/aep-destination.png){width="800" align="center"}

  宛先の設定方法について詳しくは、[Adobe Campaign Managed Cloud Services接続ドキュメント &#x200B;](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}を参照してください

* Adobe Campaign Managed Cloud Services **ソース接続**&#x200B;を使用すると、Adobe Campaign の配信ログとトラッキングログを Adobe Experience Platform に送信できます。

  これを行うには、Campaign イベントをAdobe Experience Platformに取り込むように新しいAdobe Campaign Managed Cloud Services **Source接続**&#x200B;を設定します。 Campaign インスタンスと使用するスキーマの詳細を指定し、データを取り込むデータセットを選択してから、取得するフィールドを設定します。 [Adobe Campaign Managed Cloud Services ソース接続の作成方法についてはこちらから](https://www.adobe.com/go/sources-campaign-ui-en)

  ![取り込んだレコード、バッチ、および成功ステータスを含むAdobe Campaign トラッキングログデータセットアクティビティページ &#x200B;](assets/aep-logs.png){width="800" align="center"}

## Adobe Experience Platform と Adobe Campaign の間でのプロファイル属性の同期 {#profile}

Adobe Campaign と Adobe Experience Platform を接続すると、Adobe Experience Platform 上のプロファイルに関連付けられた追加のプロファイル属性を取り込み、Adobe Campaign データベース内で更新されるように同期プロセスを導入できます。

例えば、Adobe Experience Platform でオプトインとオプトアウトの値を取り込んでいるとします。 この接続を使用すると、これらの値を Adobe Campaign に取り込み、定期的に更新されるように同期プロセスを導入できます。

>[!NOTE]
>
>プロファイル属性の同期は、Adobe Campaign データベースに既に存在するプロファイルで使用できます。

Adobe Experience Platform プロファイル属性を Adobe Campaign と同期する主な手順を以下に示します。

1. Adobe Experience Platform 宛先カタログにアクセスし、新しい **[!UICONTROL Adobe Campaign Managed Cloud Services]** 接続を作成します。
1. 使用する Campaign インスタンスの詳細を指定し、同期タイプとして「**[!UICONTROL プロファイルの同期（更新のみ）]**」を選択します。

   ![Experience Platformで新しい宛先ページを設定し、Selectの同期タイプをプロファイル同期に設定します（更新のみ） &#x200B;](assets/aep-profile-sync.png){width="800" align="center"}

1. Adobe Campaign データベースに更新するプロファイルをターゲティングするセグメントを選択します。
1. Adobe Campaign に更新するプロファイル属性を設定します。
1. フローが設定されると、選択したプロファイル属性が Adobe Campaign と同期され、宛先に設定されたセグメントのターゲットとなるすべてのプロファイルに対して更新されます。

宛先の設定方法について詳しくは、[Adobe Campaign Managed Cloud Services接続ドキュメント &#x200B;](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}を参照してください