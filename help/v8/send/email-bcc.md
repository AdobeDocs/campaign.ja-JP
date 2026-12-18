---
title: BCC アドレスに対するメッセージのコピーの送信
description: Adobe Campaign で「BCC でメールを送信」をアクティブ化する方法について説明します
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 35702b81-1984-4a62-8f00-c2bc32ab2b42
TQID: 'https://experienceleague.adobe.com/gBiPYIxSPqG0ks8b680AjfJK4eY1uCovk61e3ORbKug'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 71%
---
# BCC アドレスに対するメッセージのコピーの送信 {#bcc}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;配信テンプレートでメール BCCを有効にし、送信されたメールのコピーをBCC アドレスに保持し、外部システムが処理してアーカイブできるようにするガードレールに従う方法について説明します。

>[!ENDSHADEBOX]

<!--
>[!NOTE]
>
>This capability is available starting Campaign v8.3. To check your version, refer to [this section](../start/compatibility-matrix.md#how-to-check-your-campaign-version-and-buildversion)
-->

## 「BCC でメールを送信」について {#gs-bcc}

プラットフォームから送信されたメールのコピーを保持するように Adobe Campaign を設定できます。 このオプションを使用すると、専用のBCC （ブラインドカーボンコピー）メールアドレスにメッセージを送信し、そこから外部システムを使用して処理およびアーカイブできます。

>[!CAUTION]
>
>プライバシー上の理由から、BCC メールは、個人の身元を特定できる情報（PII）を安全に保存できるアーカイブシステムで処理する必要があります。

Adobe Campaign 自体はアーカイブされたファイルを管理しません。 送信された電子メールに対応する .eml ファイルは、SMTP 電子メールサーバーなどのリモートサーバーに転送できます。

アーカイブ先は選択した BCC メールアドレスです。配信の受信者には表示されません。 BCC メールアドレスを定義したら、[配信テンプレート](create-templates.md)レベルで専用オプションを有効にする必要があります。

>[!NOTE]
>
>Managed Cloud Services のユーザーは、[アドビに連絡](../start/campaign-faq-comprehensive.md#support){target="_blank"}して、アーカイブに使用する BCC メールアドレスを伝えてください。

## 「BCC でメールを送信」を有効にする {#enable-bcc}

特定の[配信テンプレート](create-templates.md)に対して BCC を有効にするには、次の手順に従います。

1. Campaign エクスプローラーから、配信テンプレートフォルダーを参照します。 デフォルトでは、配信テンプレートは&#x200B;**[!UICONTROL リソース]**／**[!UICONTROL テンプレート]**／**[!UICONTROL 配信テンプレート]**&#x200B;フォルダーに保存されます。
1. 配信テンプレートを編集して BCC で更新します。
1. 「**[!UICONTROL プロパティ]**」ボタンをクリックします。
1. 「**[!UICONTROL 配信]**」タブで、「**[!UICONTROL 強化されたMTA]**&#x200B;を使用したBCCの電子メール」オプションを確認します。

   ![強化されたMomentum オプションがハイライト表示されたメール BCCの配信プロパティ配信タブ &#x200B;](assets/email-bcc.png)

1. 「**[!UICONTROL OK]**」をクリックして確定します。

このテンプレートに基づく各配信に対するすべての送信済みメッセージのコピーが、プラットフォームに設定済みの「BCC でメールを送信」アドレスに送信されます。

## ガードレールとレコメンデーション {#recommendations-bcc}

Adobe Campaign で「BCC でメールを送信」を使用する場合、次のガードレールとレコメンデーションが適用されます。

* BCC に設定できるメールアドレスは 1 つだけです。

* BCC アドレスに、送信されるすべてのメールをアーカイブするだけの受信容量があることを確認します。

* BCC でメールを送信<!--with Enhanced MTA-->は、受信者に配信する前に BCC メールアドレスに配信することで、元の配信がバウンスした場合でも BCC メッセージが送信される可能性があります。 バウンスについて詳しくは、[配信エラーについて](delivery-failures.md)を参照してください。

* BCC アドレスに送信された電子メールは開封およびクリックしないでください。これらのアクティビティは、送信分析から&#x200B;**[!UICONTROL 合計開封数]**&#x200B;および&#x200B;**[!UICONTROL クリック数]**&#x200B;で考慮されているため、計算が誤っている可能性があります。

<!--Only successfully sent emails are taken in account, bounces are not.-->
