---
title: ミッドソーシングインフラストラクチャでの SMS
description: ミッドソーシングインフラストラクチャでの SMS 配信の設定方法について説明します
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: b5eb9eaa-0ca8-478c-9ed5-e5006e9b5609
TQID: 'https://experienceleague.adobe.com/JMj3tFG6i-bWXlEGyvFzlNpAj4fZoqZC4mdej5N3Qcw'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 68%
---
# ミッドソーシングインフラストラクチャでの SMS {#sms-mid}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、SMS オペレーター、SMS外部アカウント、およびSMPP外部アカウントを作成する方法と、外部アカウントを参照する配信テンプレートを設定して、ミッドソーシングインフラストラクチャでの送信プロセスを合理化する方法について説明します。

>[!ENDSHADEBOX]

ミッドソーシングインフラストラクチャでの SMS 配信の送信には、以下が必要です。

1. ミッドサーバーでの SMS オペレーター。 [詳しくは、作成方法を参照してください](#sms-operator-mid)
1. 以前に作成したオペレーターを使用するマーケティングサーバー上の SMS 外部アカウント。 [詳しくは、作成方法を参照してください](#sms-external-account)
1. チャネルとミッドソーシング配信モードを指定する、ミッドサーバー上の SMPP 外部アカウント。 [詳しくは、作成方法を参照してください](#smpp-external-account-mid)
1. 送信プロセスを効率化するために、外部アカウントを参照する配信テンプレート。 [詳しくは、作成方法を参照してください](#sms-delivery-template)

## ミッドサーバーでの SMS オペレーターの作成 {#sms-operator-mid}

まず、マーケティングサーバー上の SMS 外部アカウントで使用される SMS オペレーターをミッドサーバー上に作成する必要があります。

SMS オペレーターを作成するには、次の手順に従います。

1. **[!UICONTROL 管理]**／**[!UICONTROL アクセス管理]**／**[!UICONTROL オペレーター]**&#x200B;で、「**[!UICONTROL 新規]**」をクリックし、開いた新しいウィンドウのフォームに入力します。

   * **[!UICONTROL 名前（ログイン）]**&#x200B;と&#x200B;**[!UICONTROL ラベル]**&#x200B;は必須です。
   * パスワードは必須ではありませんが、セキュリティを確保するために強くお勧めします。

   名前（ログイン）は、後からミッドサーバーで SMPP 外部アカウントに名前を付けるために使用します。

   ![名前（ログイン）、パスワードとラベル、および権限の「追加」ボタンを持つミッドサーバー上の新しいSMS オペレーターフォーム &#x200B;](assets/smsoperator_mid.png){zoomable="yes"}

1. **[!UICONTROL グループとネームド権限]**&#x200B;パートで、「**[!UICONTROL 追加]**」ボタンをクリックします。
開いた新しいウィンドウで、**[!UICONTROL フォルダー]**&#x200B;リストで「**[!UICONTROL ネームド権限]**」を選択し、右側のリストで「**[!UICONTROL 管理]**」を選択します。

1. 「**[!UICONTROL OK]**」ボタンをクリックします。

   ![管理者が選択した権限を持つグループまたは名前付き権限ダイアログを追加](assets/smsoperator_rights.png){zoomable="yes"}

1. 「**[!UICONTROL 保存]**」ボタンをクリックして、SMS オペレーターの作成を完了します。

   管理権限が追加され、保存ボタンが強調表示された![SMS オペレーターフォーム &#x200B;](assets/smsoperator_save.png){zoomable="yes"}

オペレーターリストで確認できるようになりました。

![新しいMid sms オペレーター（smsOperator）を表示するオペレーターリスト &#x200B;](assets/smsoperator_list.png){zoomable="yes"}

## マーケティングサーバーでの SMS 外部アカウントの作成 {#sms-external-account}

ミッドインフラストラクチャでは、次のように、マーケティングサーバー上にSMS外部アカウントを作成する必要があります

>[!IMPORTANT]
>
>複数の外部 SMS アカウントに同じアカウントとパスワードを使用すると、アカウント間で競合や重複が生じる可能性があります。 詳しくは、[SMS のトラブルシューティングページ](smpp-connection.md#sms-troubleshooting)を参照してください。

1. **[!UICONTROL 管理]**／**[!UICONTROL プラットフォーム]**／**[!UICONTROL 外部アカウント]**&#x200B;で、**[!UICONTROL 新規]**&#x200B;アイコンをクリックします

   新しいアイコンがハイライト表示された管理/プラットフォームの![外部アカウントリスト &#x200B;](assets/sms_extaccount.png){zoomable="yes"}

1. 外部アカウントの&#x200B;**[!UICONTROL ラベル]**&#x200B;と&#x200B;**[!UICONTROL 内部名]**&#x200B;を設定します。 アカウントタイプを&#x200B;**[!UICONTROL ルーティング]**&#x200B;として定義し、「**[!UICONTROL 有効]**」ボックスをオンにして、チャネルに「**[!UICONTROL モバイル（SMS）]**」、配信モードに「**[!UICONTROL ミッドソーシング]**」を選択します。

   ![外部アカウントの「一般」タブ：ルーティングタイプ、有効、モバイル（SMS）チャネル、ミッドソーシング配信モード &#x200B;](assets/mid_smsextaccount.png){zoomable="yes"}

1. 「**[!UICONTROL ミッドソーシング]**」タブで、ミッドソーシングサーバーの URL と、ミッドサーバーで以前に作成した SMS オペレーターをフォームに入力します。

   「**[!UICONTROL 接続をテスト]**」ボタンをクリックして、接続を確認します。

   ![&#x200B; サーバーURL、SMS オペレーターアカウント、パスワードおよび接続ボタンのテストを含む「ミッドソーシング」タブ &#x200B;](assets/midtab_smsextaccount.png){zoomable="yes"}

1. 「**[!UICONTROL 保存]**」をクリックします。

## ミッドサーバーでの SMPP 外部アカウントの作成 {#smpp-external-account-mid}

>[!IMPORTANT]
>
>複数の外部 SMS アカウントに同じアカウントとパスワードを使用すると、アカウント間で競合や重複が生じる可能性があります。 [SMS のトラブルシューティングページ](smpp-connection.md#sms-troubleshooting)を参照してください。

目標は、ミッドサーバー上に SMPP 外部アカウントを確立することです。

これを行うには、次の手順に従います。

1. ミッドサーバーの&#x200B;**[!UICONTROL 管理]**／**[!UICONTROL プラットフォーム]**／**[!UICONTROL 外部アカウント]**&#x200B;で、**[!UICONTROL 新規]**&#x200B;アイコンをクリックします

1. 外部アカウントの&#x200B;**[!UICONTROL ラベル]**&#x200B;と&#x200B;**[!UICONTROL 内部名]**&#x200B;を設定します。

   >[!WARNING]
   >
   >内部名を割り当てる際は、指定された命名規則（`SMS Operator Name_Internal Name of the Marketing SMS external account`）に従ってください。
   >

   アカウントタイプを&#x200B;**[!UICONTROL ルーティング]**&#x200B;として定義し、「**[!UICONTROL 有効]**」ボックスをオンにして、チャネルに「**[!UICONTROL モバイル（SMS）]**」、配信モードに「**[!UICONTROL 一括配信]**」を選択します。
   ![&#x200B; ミッドサーバーの外部アカウントの「一般」タブ：ルーティングタイプ、有効、モバイル（SMS）チャネルおよび一括配信モード &#x200B;](assets/mid_extaccount.png){zoomable="yes"}

1. 「**[!UICONTROL モバイル]**」タブで、**[!UICONTROL コネクタ]**&#x200B;ドロップダウンリストにある&#x200B;**[!UICONTROL 拡張された汎用 SMPP]** をそのままにしておきます。

   デフォルトでは、「**[!UICONTROL 専用プロセスを通じてメッセージを送信]**」ボックスがオンになっています。

   ![拡張汎用SMPP コネクタを使用したモバイルタブと、専用プロセスを介したメッセージの送信のチェック &#x200B;](assets/sms_extaccount_connector.png){zoomable="yes"}

   接続を設定するには、このフォームのタブに入力する必要があります。 詳しくは、[SMPP 外部アカウントの詳細情報](smpp-external-account.md#smpp-connection-settings)を参照してください。

## 配信テンプレートの設定 {#sms-delivery-template}

SMS配信の作成を容易にするには、すべての設定が参照されるSMS配信テンプレートを作成します。

マーケティングサーバーの&#x200B;**[!UICONTROL リソース]**／**[!UICONTROL テンプレート]**／**[!UICONTROL 配信テンプレート]**&#x200B;で、既存のモバイル配信テンプレートを右クリックし、「**[!UICONTROL 複製]**」を選択します。

![&#x200B; モバイル（SMS）テンプレートのコンテキストメニューで重複を選択した配信テンプレートリスト &#x200B;](assets/sms_template_duplicate.png){zoomable="yes"}

テンプレートの&#x200B;**[!UICONTROL ラベル]**&#x200B;と&#x200B;**[!UICONTROL 内部名]**&#x200B;を簡単に認識できるように変更し、「**[!UICONTROL プロパティ]**」ボタンをクリックします。

![&#x200B; ラベルおよび内部名フィールドとプロパティ ボタンが強調表示された重複した配信テンプレート &#x200B;](assets/sms_template_name.png){zoomable="yes"}

「**[!UICONTROL 一般]**」タブの&#x200B;**[!UICONTROL ルーティング]**&#x200B;で、SMPP 外部アカウントを選択します。

![配信プロパティ一般タブ。ルーティング フィールドがSMPP外部アカウントに設定されている](assets/mid_template.png){zoomable="yes"}

「**[!UICONTROL SMS]**」タブでは、テンプレートにオプションのパラメーターを追加できます。

![一般的なパラメーターとオプションのSMPP パラメーター（TLV）を含む配信プロパティ SMS タブ &#x200B;](assets/sms_template_properties.png){zoomable="yes"}

[詳しくは、この SMS タブの設定を参照してください](sms-delivery-settings.md)。
