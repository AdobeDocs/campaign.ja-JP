---
title: SMS コンテンツの定義とパーソナライズ
description: SMS 配信のコンテンツを定義してパーソナライズする方法について説明します。
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 71d9376c-86e8-41ec-92dc-863455d40c7a
TQID: 'https://experienceleague.adobe.com/N4C8Rkg-Kl-82FCZAvJ12KofuRObW170ySJaCHgW5wM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 58%
---
# SMS コンテンツの定義 {#sms-content}

>[!BEGINSHADEBOX]

**このページで：** パーソナライゼーションの設定を確認できるように、SMS テキストの入力、パーソナライゼーション フィールドの挿入、受信者の選択によるメッセージのプレビューを行う方法について説明します。

>[!ENDSHADEBOX]

SMS 配信のコンテンツを設定するには：

1. 「**[!UICONTROL テキストコンテンツ]**」タブにメッセージのコンテンツを入力します。

   ![&#x200B; メッセージテキストが入力されたSMS配信の「テキストコンテンツ」タブ &#x200B;](assets/sms_content.png){zoomable="yes"}

1. パーソナライゼーションフィールドを挿入するか（例えば、名前を追加する）、定義済みのパーソナライゼーションブロックを挿入するか（例えば、挨拶を追加する）、メッセージをパーソナライズできます。 パーソナライゼーションボタンをクリックして、次の項目を追加します。

   ![受信者のサブメニューに名前とその他のフィールドが表示されているSMS テキストコンテンツでPersonalization メニューを開く](assets/sms_perso.png){zoomable="yes"}

   例えば、**[!UICONTROL 受信者]**／**[!UICONTROL 名]**&#x200B;をクリックすると、SMS コンテンツが次のようにパーソナライゼーションフィールドで更新されます。

   ![&#x200B; メッセージに挿入された名パーソナライゼーションフィールドを含むSMS テキストコンテンツ &#x200B;](assets/sms_perso_recipient.png){zoomable="yes"}

   Adobe Campaignのパーソナライゼーションについて詳しくは、[&#x200B; パーソナライゼーションの基本を学ぶ](../personalize.md)を参照してください。

1. 配信コンテンツは、「**[!UICONTROL プレビュー]**」タブからプレビューできます。 パーソナライゼーション設定を確認するには、**[!UICONTROL パーソナライゼーションをテスト]**&#x200B;ドロップダウンリストをクリックし、受信者を選択します。

   ![受信者を選択するために、「パーソナライゼーションをテスト」ドロップダウンを開いたSMSの「プレビュー」タブ &#x200B;](assets/sms_preview.png){zoomable="yes"}

   パーソナライゼーションを行った SMS の次のプレビューを確認できます。

   ![名が受信者の値に置き換えられたSMS プレビュー（テキストとして表示、電話のモックアップで表示） &#x200B;](assets/sms_preview_phone.png){zoomable="yes"}

>[!NOTE]
>
>* SMS メッセージの文字数には制限があり、Latin-1（ISO-8859-1）コードページを使用する場合は 160 字以内です。 メッセージが Unicode で作成されている場合、上限は 70 文字です。 また、使用する文字によってメッセージの長さ制限が変化することがあります。 メッセージの長さについて詳しくは、[SMS 文字の表記変更について](smpp-external-account.md#smpp-channel-settings)の節を参照してください。
>
>* パーソナライゼーションフィールドまたは条件付きコンテンツが含まれる場合、メッセージのサイズは受信者によって異なります。 メッセージの長さはパーソナライゼーションを適用した後の状態で評価する必要があります。
>
>*分析を開始すると、メッセージの長さがチェックされ、制限を超える場合は警告が表示されます。

配信のコンテンツを作成したら、[オーディエンスを選択](sms-audience.md)できます。
