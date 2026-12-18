---
product: campaign
title: クロスチャネル配信
description: クロスチャネル配信の詳細を説明します
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fedcffcd-cf9b-4c3d-bd25-cb87dda30192
TQID: 'https://experienceleague.adobe.com/hD15kwTxO1uHeIQjrozZmONmVWI5ZrMn40ORMwrGbf8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '387'
ht-degree: 67%
---
# クロスチャネル配信{#cross-channel-deliveries}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、受信者が一度に多すぎる配信を受け取らないように、受信者をクエリアクティビティでターゲットとし、分割アクティビティで分割し、待機アクティビティを使用して配信を選択するキャンペーンワークフローを構築する方法を説明します。

>[!ENDSHADEBOX]

クロスチャネル配信は、キャンペーンワークフローアクティビティの「**[!UICONTROL 配信]**」タブから使用可能です。[&#128279;](campaign-workflows.md)

配信のベースとするテンプレートを選択し、そのコンテンツを定義します。

各種ターゲティングアクティビティを使用して、ワークフローの配信アップストリームのターゲットを指定できます。

以下の例では、プッシュ通知購読者にメールまたは SMS を送信してから 1 週間後にプッシュ通知を通知するワークフローを作成する方法を説明します。 手順は次のとおりです。

1. キャンペーンを作成します。
1. キャンペーンの「**[!UICONTROL ターゲティングとワークフロー]**」タブで、**[!UICONTROL クエリ]**&#x200B;アクティビティを追加します。
1. クエリを設定します。ターゲットディメンションとしてプッシュ通知を購読している受信者を選択します。

   >[!NOTE]
   >
   >プッシュ通知の場合は、**購読者のアプリケーション**&#x200B;のターゲットディメンションを使用します。

   ![&#x200B; フィルターを適用するドキュメントとして、購読者アプリケーションのスキーマを選択したクエリ アクティビティ。](assets/cross_channel_delivery_1.png)

1. クエリにフィルター条件を追加します。 この場合、モバイル番号またはメールアドレスを持つ受信者を選択します。

   ![&#x200B; モバイルを含むクエリ フィルターが空ではなく、メールのOr条件が空ではありません。](assets/cross_channel_delivery_2.png)

1. ワークフローに&#x200B;**[!UICONTROL 分割]**&#x200B;アクティビティを追加して、モバイル番号を持つ受信者とメールアドレスを持つ受信者を分割します。
1. 「**[!UICONTROL 配信]**」タブで、各ターゲットに対する配信を選択します。

   ワークフローの配信アクティビティをダブルクリックして、従来の配信ウィザードと同じ方法で配信を作成します。

   ![&#x200B; クエリと分割を含むキャンペーンワークフローは、モバイル配信とメール配信につながります。](assets/cross_channel_delivery_3.png)

1. 受信者が一度に多くの配信を受信しないように、**[!UICONTROL 待機]**&#x200B;アクティビティを追加および設定します。
1. **[!UICONTROL 分割]**&#x200B;アクティビティを追加して、iOS または Android モバイルアプリケーションの購読者を分割します。

   各オペレーティングシステム用のサービスを選択します。

   ![選択したAndroid モバイルアプリのターゲットディメンションおよびサブスクライバーとしてのサブスクライバーアプリケーションを含むクエリ ダイアログ。](assets/cross_channel_delivery_4.png)

1. 各オペレーティングシステム用のモバイルアプリケーション配信を選択および設定します。

   ![電子メールおよびSMS配信が待機アクティビティに参加し、分割してiOSをプッシュおよびAndroid配信をプッシュするワークフロー](assets/cross_channel_delivery_5.png)
