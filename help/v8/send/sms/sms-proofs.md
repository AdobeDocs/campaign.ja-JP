---
title: SMS の配達確認の送信
description: SMS 配信の配達確認の送信方法について学ぶ
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: d2ec4d92-7f00-47c8-98e6-0613d6387de0
TQID: 'https://experienceleague.adobe.com/mAVky406-MXlkv76bqxfmolzhemVCUYKhQF1ESceRdE'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '377'
ht-degree: 69%
---
# SMS 配信の配達確認の送信 {#sms-proof}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;特定のプルーフターゲット、アドレス置換、シードアドレスを使用してSMS配信のプルーフを送信し、分析を実行して、コンテンツがオーディエンスに送信される前に承認されていることを確認する方法を説明します。

>[!ENDSHADEBOX]

アドビでは、配信の検証サイクルを設定することを強くお勧めします。 コンテンツをオーディエンスに送信する前に、必ず承認するようにしてください。

SMS 配信の配達確認を送信して、検証できます。

1. 「**[!UICONTROL 配達確認を送信]**」ボタンをクリックすると、ウィンドウが開きます

   ![&#x200B; ターゲティングモードのリストを含むプルーフダイアログを送信する：特定のプルーフターゲット、アドレス置換、シードアドレス、またはその両方](assets/proof_targeting.png){zoomable="yes"}

   配達確認を送信するには、次の複数のモードがあります。

   * **[!UICONTROL 特定の配達確認ターゲットの定義]**：配達確認ターゲットとして、データベース内のアドレスをフィルタリングしてクエリを実行できます
   * **[!UICONTROL アドレスの代用]**：テストアドレスを入力し、ターゲット受信者データを使用してコンテンツを検証できます。 代用アドレスは、手動で入力することも、ドロップダウンリストから選択することもできます。 関連する[列挙](../../config/enumerations.md)は&#x200B;**[!UICONTROL 代替アドレス （rcpAddress）]**&#x200B;です。
     デフォルトでは、代用はランダムに実行されますが、「**[!UICONTROL 詳細]**」アイコンを使用して、メインターゲットから特定の受信者を選択することもできます。
   * **[!UICONTROL シードアドレス]**：プルーフのターゲットになるようにシードアドレスにアクセスできます。 これらのアドレスは、ファイルからインポートするか、手動で入力できます。
   * **[!UICONTROL 特定のターゲットとシードアドレス]**：シードアドレスと受信者のアドレスを組み合わせることができます。

1. **[!UICONTROL ターゲティングモード]**&#x200B;を選択したら、それに応じて配達確認アドレスを追加します

   次の例では、「**[!UICONTROL 特定の配達確認ターゲットの定義]**」を選択し、受信者を追加します。

   ![受信者1人が追加され、分析ボタンが表示された特定のプルーフターゲットモードの定義で、プルーフダイアログを送信する](assets/proof_recipient.png){zoomable="yes"}

1. 「**[!UICONTROL 分析]**」ボタンをクリックします。
Adobe Campaign では、配達確認の送信を検証する前にすべてのコントロールを実行します。 分析の最後に表示される「**[!UICONTROL 配信を確定]**」ボタンがクリックできるようになります。

   ![分析後にプルーフダイアログを送信：準備完了、送信する1つのメッセージ、分析ログ、配信の確認ボタン &#x200B;](assets/proof_analyze.png){zoomable="yes"}

1. SMS 配信の配達確認を送信するには、「**[!UICONTROL 配信を確定]**」ボタンをクリックします。

このステージですべてが正常であれば、次に進んで [SMS 配信をオーディエンスに送信](sms-audience.md)できます。
