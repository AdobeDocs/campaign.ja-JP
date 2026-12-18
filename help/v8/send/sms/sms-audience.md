---
title: SMS のオーディエンスの選択
description: SMS 配信のオーディエンスの設定方法について説明します
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: e0603a4d-cde1-4199-a164-bf0c992ba937
TQID: 'https://experienceleague.adobe.com/4cHoMu9X1jYoyfbhCdwp5ecssubi-WDpzjXUzfyIq3I'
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
source-wordcount: '637'
ht-degree: 65%
---
# SMS 配信のオーディエンスの選択 {#sms-audience}

>[!BEGINSHADEBOX]

**このページ：** Adobe Campaign データベースからターゲットを選択して制限フィルターを追加する方法、または外部ファイルを使用して、データベースに含まれていないオーディエンスに配信を送信する方法を説明します。

>[!ENDSHADEBOX]

オーディエンスを選択する前に、[オーディエンスについて詳しくは、こちらを参照してください](../../audiences/gs-audiences.md)。

ほとんどの場合、配信のメインターゲットはAdobe Campaign データベース（デフォルトモード）から抽出されます。 ただし、オーディエンスは、外部ファイルに保存することもできます。 [詳しくは、この節を参照してください](#external-audience)。

## Adobe Campaign のオーディエンス

配信のオーディエンスを選択するには、次の手順に従います。

1. 配信エディターで、**[!UICONTROL から]** リンクをクリックします。 **[!UICONTROL ターゲットを選択]**&#x200B;ウィンドウが開きます

1. オーディエンスはAdobe Campaign データベースに保存されているので、「**[!UICONTROL Main target]**」タブで「**[!UICONTROL Defined in the database]**」オプションを選択します。

   「データベースで定義」オプションが選択された![Select ターゲットダイアログ。宛先リンク &#x200B;](assets/audience_to.png){zoomable="yes"}から開きます。

1. ドロップダウンリストで「**[!UICONTROL ターゲットマッピング]**」を選択します。 Adobe Campaignのデフォルトのターゲットマッピングは、**[!UICONTROL nms:recipient]** スキーマに基づく受信者です。

   他のターゲットマッピングも使用でき、一部のターゲットマッピングは特定の設定に関連付けることができます。 ターゲットマッピングについて詳しくは、[ターゲットマッピングの操作](../../audiences/target-mappings.md)を参照してください。

1. 「**[!UICONTROL 追加]**」ボタンをクリックし、制限フィルターを定義します。

   次に、適用するフィルターのタイプを選択します。

   ![&#128279;](assets/audience_filters.png){zoomable="yes"}から選択するターゲットタイプとユーザーフィルターを一覧表示するSelect target element ダイアログ

   使用するターゲットタイプを選択し、「**[!UICONTROL 次へ]**」ボタンをクリックします。

   次のターゲットタイプがデフォルトで用意されています。

   * **[!UICONTROL フィルター条件]**：クエリを定義して結果を表示できます。
   * **[!UICONTROL 受信者のリスト]**：オーディエンスを含む準備したリストを選択できます
   * **[!UICONTROL 受信者]**：テーブル内の受信者を直接選択できます。
   * **[!UICONTROL フォルダーに含まれている受信者]**：エクスプローラーのナビゲーションツリーでフォルダーを選択できます
   * **[!UICONTROL 配信の受信者]**：以前の配信のオーディエンスを選択できます
   * **[!UICONTROL フォルダーに属する配信の受信者]**：特定のフォルダー内のすべての配信のオーディエンスを選択できます
   * **[!UICONTROL 情報サービスの購読者]**：このオプションでは、作成する配信のターゲットとなる受信者が購読する必要のあるニュースレターを選択できます。
   * **[!UICONTROL ユーザーフィルター]**：定義済みフィルターを使用できます。

   「**[!UICONTROL このセグメントから受信者を除外]**」オプションを使用すると、定義したターゲット基準を満たさない受信者をターゲットにすることができます。 これを使用するには、適切なボックスを選択し、事前に定義した、該当するプロファイルを除外するためのターゲティングを適用します。

1. ラベル フィールドにオーディエンスの名前を入力し、**[!UICONTROL 終了]** ボタンをクリックして、オーディエンスを検証します。

   ![&#x200B; ラベル mobileを持つターゲット要素定義が空ではなく、Mobile上のフィルターが表示され、ハイライト表示されます](assets/audience_finish.png){zoomable="yes"}

   **[!UICONTROL 追加]** ボタンをもう一度クリックすると、必要な数のターゲット母集団を追加できます。 また、ラベルの後にある「X」をクリックして、一部のラベルを削除することもできます。

## 外部ファイルのオーディエンス {#external-audience}

Adobe Campaignを使用して、データベースではなく、外部ファイル内のオーディエンスに対して配信を送信できます。

その手順を次に示します。

1. 配信エディターで、**[!UICONTROL 宛先]**&#x200B;リンクをクリックします。 **[!UICONTROL ターゲットを選択]**&#x200B;ウィンドウが開きます

1. 「**[!UICONTROL 外部ファイルで定義]**」オプションを選択します。

   ![外部ファイルで定義されたオプションとファイル形式定義リンクを含むSelect ターゲットダイアログ &#x200B;](assets/audience_externalfile.png){zoomable="yes"}

1. デフォルトでは、受信者はデータベースにインポートされます。 この場合は、「**[!UICONTROL ターゲットマッピング]**」を選択する必要があります。 ターゲットマッピングについて詳しくは、[ターゲットマッピングの操作](../../audiences/target-mappings.md)を参照してください。

   それ以外の場合は、「**[!UICONTROL 受信者をデータベースにインポートしない]**」を選択することもできます。

1. ファイルをインポートする場合は、**[!UICONTROL ファイルフォーマットの定義...]** リンクをクリックし、外部ファイルを選択して設定します。

1. 「**[!UICONTROL 終了]**」ボタンをクリックして、オーディエンスを検証します。
