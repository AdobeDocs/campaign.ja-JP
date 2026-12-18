---
title: Campaign と Adobe Experience Cloud トリガーの使用
description: Campaign と Adobe Experience Cloud トリガーの使用方法を説明します
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 46%
---
# Campaign と Experience Cloud トリガーの連携

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;トリガーのアーキテクチャと前提条件を確認し、OAuth プロジェクトを作成し、Adobe Campaignで資格情報を追加し、パイプラインを設定して、ユーザーアクションの直後にマーケティングアクションを実行できるようにする方法について説明します。

>[!ENDSHADEBOX]

>[!NOTE]
>
>Managed Cloud Services ユーザーとして Experience Cloudトリガーを Campaign に実装する場合は、[アドビにお問い合わせ](../start/campaign-faq-comprehensive.md#support)ください。 この機能は、製品の一部としてすぐには利用できません。

Experience Cloud トリガーを使用すると、パイプラインを使用して Adobe Campaign と Adobe Analytics の間でデータを接続できます。 パイプラインは、web サイトからユーザーのアクションまたはトリガーを取得します。 カートの放棄は、トリガーの一例です。 トリガーが Adobe Campaign で処理されて、ほぼリアルタイムでメールが送信されます。

トリガーは、利用者の行動に続いて短い時間内にマーケティング行動を実行します。 通常の応答時間は 1 時間未満です。 トリガーを利用すれば、設定は最小限に抑えられ、サードパーティが関与することもないため、より俊敏に統合できます。 また、マーケティング活動のパフォーマンスに影響を与えることなく、大量のトラフィックにも対応します。例えば、毎時100万件のトリガーを処理できます。

[Experience Cloud トリガー](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=ja){target="_blank"}を作成し、重要な消費者行動を特定、定義、監視する方法について説明します。

## トリガー基盤 {#triggers-architecture}

パイプライン化されたプロセスは、常にAdobe Campaign マーケティングサーバー上で実行されます。 パイプラインに接続し、イベントを取得してただちに処理します。

![](assets/triggers_2.png)

パイプライン化されたプロセスは、認証サービスを使用してAdobe CX Enterpriseにログインし、秘密鍵を送信します。 認証サービスがトークンを返します。 トークンは、イベント取得時の認証に使用されます。

## 前提条件 {#adobe-io-prerequisites}

この実装を開始する前に、次のことを確認してください。

* 有効な&#x200B;**組織ID**：組織IDはAdobe CX Enterprise内の一意のIDで、Visitor ID サービスやIMS Single Sign-On （SSO）などに使用されます。 [詳細情報](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=ja){target="_blank"}
* 組織への&#x200B;**開発者アクセス**&#x200B;です。 組織のシステム管理者は、**単一の製品プロファイルへの開発者の追加**&#x200B;の手順（詳しくは[このページ](https://helpx.adobe.com/jp/enterprise/using/manage-developers.html){target="_blank"}を参照）に従って、トリガーに関連する Adobe Analytics 製品の `Analytics - {tenantID}` 製品プロファイルに対するアクセス権を開発者に提供する必要があります。

## 実装手順 {#implement}

CampaignとExperience Cloud トリガーを実装するには、OAuth プロジェクトを作成し、Adobe Campaignに資格情報を追加してパイプラインを設定します。 設定手順について詳しくは、[&#x200B; パイプラインの設定](../integrations/configuring-pipeline.md)を参照してください。
