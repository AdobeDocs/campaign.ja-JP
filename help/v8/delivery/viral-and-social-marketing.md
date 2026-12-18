---
product: campaign
title: バイラルおよびソーシャルマーケティング
description: バイラルおよびソーシャルマーケティング
feature: Social Marketing
version: Campaign v8, Campaign Classic v7
exl-id: 10fd561f-1b07-490e-9f66-d67e44a0def5
TQID: 'https://experienceleague.adobe.com/gqy658GwCAAH6KoDuzsYLqn-U2YgKaSeIKdpsy0cuYY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
  - id: c35aa8ae-39a1-5077-a11b-97cb512e4004
    internal-label: Social Marketing
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '668'
ht-degree: 89%
---
# バイラルおよびソーシャルマーケティング{#viral-and-social-marketing}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、ソーシャル ネットワーク共有リンクを追加する方法、メッセージを友人に転送する方法、ソーシャル ネットワーク共有を追跡して、配信受信者またはweb サイト訪問者がネットワークと情報を共有できるようにする方法を説明します。

>[!ENDSHADEBOX]

Adobe Campaign では、バイラルマーケティングを促進するツールを設定できます。

これにより、配信受信者やweb サイト訪問者は、X （旧Twitter）プロファイルへのリンクの追加から友人へのメッセージ送信まで、ネットワークで情報を共有できます。

![](assets/s_ncs_user_viral_icons.png)

>[!CAUTION]
>
>追加されるリンクを正しく機能させるには、対応するミラーページを使用可能にする必要があります。 そのためには、配信にミラーページへのリンクを含めます。

## ソーシャルネットワーク：リンクの共有 {#social-networks--sharing-a-link}

配信の受信者がソーシャルネットワークのメンバーとメッセージのコンテンツを共有できるようにするには、対応するパーソナライゼーションブロックを含める必要があります。

![](assets/s_ncs_user_viral_add_link.png)

>[!NOTE]
>
>デフォルトでは、このリンクはブロックリストに表示されません。 このリンクにアクセスするには、「**[!UICONTROL その他]**」をクリックし、「**[!UICONTROL ソーシャルネットワーク共有リンク]**」ブロックを選択します。

![](assets/s_ncs_user_viral_add_link_via_others.png)

レンダリングは次のようになります。

![](assets/s_ncs_user_viral_add_link_rendering.png)

表示されているいずれかのソーシャルネットワークのアイコンを受信者がクリックすると、受信者のアカウントに自動的にリダイレクトされ、リンクを介してメッセージコンテンツを共有できます。 これにより、ソーシャルネットワークのメンバーがそのコンテンツにアクセスできるようになります。

>[!NOTE]
>
>このパーソナライゼーションブロックには、メッセージの送信やソーシャルネットワークでの共有をおこなうためのリンクが含まれます。 ブロックの内容はニーズに合わせて変更できます。 ただし、設定できるのは上級ユーザーに限られます。 対応するパーソナライゼーションブロックを編集するには、Adobe Campaign ツリーの&#x200B;**[!UICONTROL リソース／キャンペーン管理／パーソナライゼーションブロック]**&#x200B;ノードに移動します。

## バイラルマーケティング：友人への転送 {#viral-marketing--forward-to-a-friend}

バイラルサービスによって、紹介タイプのアクションが可能になります。これは、友人にメッセージを転送できるようにするアクションです。 転送を受ける側（被転送者）のプロファイルはデータベース（専用テーブル）に一時的に保存されます。 転送されるメッセージには、被転送者に購読登録を勧めるリンクが含まれています。被転送者が購読登録すると、被転送者の情報が Adobe Campaign データベースに追加されます。

メッセージの転送は、ソーシャルネットワークリンクと同じ原理に基づいています。

次のような流れになります。

1. メッセージの本文に「**[!UICONTROL ソーシャルネットワーク共有リンク]**」パーソナライゼーションブロックを追加します。
1. メッセージの受信者は、**[!UICONTROL メール]**&#x200B;アイコンをクリックして、このメッセージを 1 人以上の友人に送信できます。

   ![](assets/s_ncs_user_viral_email_link.png)

   紹介フォームを使用して、被転送者のメールアドレスを入力できます。

   ![](assets/s_ncs_user_viral_email_msg.png)

   メッセージの受信者が「**[!UICONTROL 次へ]**」ボタンをクリックすると、メッセージが送信されます。

   >[!NOTE]
   >
   >このメッセージのコンテンツは、ニーズに合わせてパーソナライズできます。 このメッセージは、**[!UICONTROL 元のメッセージを転送]**&#x200B;テンプレートをベースとして作成されます。このテンプレートは、**[!UICONTROL 管理／キャンペーン管理／テクニカル配信テンプレート]**&#x200B;ノードに保存されています。
   >
   >メッセージ転送フォームを変更して、被転送者が使用できるようにすることも可能です。そのためには、**[!UICONTROL リソース／オンライン／Web アプリケーション]**&#x200B;ノードに保存されている&#x200B;**共有用のフォーム** Web アプリケーションを変更する必要があります。

1. 転送されたメッセージ内には、被転送者が自分のプロファイルをデータベースに保存できるリンクが含まれており、 そのためのフォームが表示されます。

   ![](assets/s_ncs_user_viral_create_account_form.png)

   >[!NOTE]
   >
   >この設定はカスタマイズできます。 そのためには、**[!UICONTROL リソース／オンライン／Web アプリケーション]**&#x200B;ノードに保存されている&#x200B;**受信者を登録** Web アプリケーションを変更する必要があります。
   >
   >Web アプリケーションについて詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-applications/about-web-applications){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

   被転送者が承認すると、確認メッセージが送信されます。確認メッセージ内のリンクを有効化すると、被転送者の情報が登録されます。 このメッセージは、**[!UICONTROL 登録の確認]**&#x200B;テンプレートをベースとして作成されます。このテンプレートは、**[!UICONTROL 管理／キャンペーン管理／テクニカル配信テンプレート]**&#x200B;ノードに保存されています。

   被転送者がデータベースの&#x200B;**受信者**&#x200B;フォルダーに追加され、（デフォルトでは）**ニュースレター**&#x200B;情報サービスに購読登録されます。

## ソーシャルネットワーク共有のトラッキング {#tracking-social-network-sharing}

共有と、共有された情報へのアクセスがトラッキングされます。 Adobe Campaign が収集するこの情報には、次の 2 つの場所でアクセスできます。

* （個別または受信者ごとの）配信の「**[!UICONTROL トラッキング]**」タブ

  ![](assets/s_ncs_user_network_del_tracking_tab.png)

* 専用の&#x200B;**[!UICONTROL ソーシャルネットワークへの共有アクティビティ]**&#x200B;レポート

  ![](assets/s_ncs_user_viral_report.png)
