---
title: トランザクションメッセージ用のテンプレートの作成と公開
description: トランザクションメッセージ用のテンプレートを作成して公開する方法を学ぶ
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 858c9216-c5a0-4bf9-b4b0-91e403293f73
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uHf2o7h-iEwuPhNgjT-sAOES0A-uzpye9UGgZkgxdOA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1586'
ht-degree: 74%
---
# トランザクションメッセージ用のテンプレートの作成と公開{#template-transactional-messages}

>[!BEGINSHADEBOX]

**このページ：** テンプレートとそのコンテンツを作成し、シードアドレス、プレビューおよびプルーフでテストし、公開して、リアルタイムおよびバッチイベントにリンクされたメッセージを送信できるようにする方法を説明します。

>[!ENDSHADEBOX]

各イベントは、パーソナライズされたメッセージをトリガーできます。 そのためには、各イベントタイプと一致するメッセージのテンプレートを作成する必要があります。 テンプレートには、トランザクションメッセージをパーソナライズするのに必要な情報が含まれています。 また、テンプレートを使用すると、メッセージのプレビューを検証したり、最終ターゲットへ配信する前にシードアドレスを使用した配達確認を送信することもできます。

## テンプレートの作成{#create-message-template}

メッセージテンプレートを作成するには、次の手順に従います。

1. Adobe Campaign のツリーにて、**[!UICONTROL Message Center／トランザクションメッセージテンプレート]**&#x200B;フォルダーに移動します。
1. トランザクションメッセージテンプレートのリスト内を右クリックし、ドロップダウンメニューで「**[!UICONTROL 新規]**」を選択するか、トランザクションメッセージテンプレートのリストの上部にある「**[!UICONTROL 新規]**」ボタンをクリックします。

   ![&#x200B; トランザクションメッセージテンプレートリストの新しいボタン。メッセージテンプレートの作成に使用](assets/messagecenter_create_model_001.png)

1. 配信ウィンドウで、使用したいチャネルに適した配信テンプレートを選択します。

   ![Android、ダイレクトメール、電子メール、iOSおよびモバイルのトランザクションメッセージテンプレートを含む配信テンプレートリスト &#x200B;](assets/messagecenter_create_model_002.png)

1. 必要に応じて、ラベルを変更します。
1. 送信したいメッセージに合うイベントのタイプを選択します。 Adobe Campaign が処理するイベントのタイプは、事前に作成する必要があります。 [詳細情報](../send/transactional.md#create-event-types)

   新しいトランザクションメッセージ配信ウィンドウの![&#x200B; イベントタイプ ドロップダウン。購入とコマンドのイベントタイプを一覧表示](assets/messagecenter_create_model_003.png)

   >[!CAUTION]
   >
   >1 つのイベントタイプを複数のテンプレートにリンクすることはできません。

1. 特性と説明を入力したら、「**[!UICONTROL 続行]**」をクリックしてメッセージの本文を作成します。

## コンテンツの作成{#create-message-content}

トランザクションメッセージのコンテンツの定義、Adobe Campaign のすべての配信と同様です。 例えば、メール配信では、HTML やテキスト形式でコンテンツを作成、添付ファイルを追加、または配信オブジェクトをパーソナライズできます。 [詳細情報](../start/create-message.md)。

>[!CAUTION]
>
>メッセージに含まれる画像は、公的にアクセス可能でなければなりません。 Adobe Campaign には、トランザクションメッセージ用の画像アップロードのメカニズムがありません。\
>JSSP や web アプリとは異なり、`<%=` にはデフォルトのエスケープ機能がありません。
>
>イベントから提供されるデータを適切にエスケープする必要があります。 このエスケープ方法は、このフィールドの使用方法によって異なります。 例えば、URL 内では、encodeURIComponent を使用します。 HTML に表示する場合は、escapeXMLString を使用できます。

メッセージのコンテンツを定義したら、メッセージ本文にイベントの情報を取り入れ、パーソナライズすることができます。 イベントの情報は、パーソナライゼーションタグを使用してテキスト本文に挿入します。

![&#x200B; メッセージメニューを開いたHTML コンテンツエディターで、トランザクションメッセージにパーソナライゼーションフィールドを挿入する](assets/messagecenter_create_content.png)

* すべてのパーソナライゼーションフィールドはペイロードから取得されます。
* トランザクションメッセージ内では、1 つまたは複数のパーソナライゼーションブロックを参照できます。<!--The block content will be added to the delivery content during the publication to the execution instance.-->

パーソナライゼーションタグをメールメッセージの本文に挿入するには、次の手順に従います。

1. メッセージのテンプレートで、メールフォーマットに合うタブをクリックします（HTML またはテキスト）。
1. メッセージの本文を入力します。
1. テキスト本文に&#x200B;**[!UICONTROL リアルタイムイベント／イベント XML]** メニューを使用してタグを挿入します。

   ![HTML コンテンツにイベントパーソナライゼーションタグを挿入するためにイベント XMLが選択されたリアルタイムイベントメニュー](assets/messagecenter_create_custo_1.png)

1. 下記に示すように、タグの入力には次の構文を利用します。**要素名**.@**属性名**

   ![要素名と属性構文を使用したHTML コンテンツ内のイベントパーソナライゼーションタグ。1つのタグに下線が引かれている](assets/messagecenter_create_custo_2.png)

## トランザクションメッセージテンプレートのテスト {#test-message-template}

### シードアドレスの追加{#add-seeds}

シードアドレスを使用すると、メッセージを送信する前に、メッセージのプレビューを表示したり、配達確認を送信したり、メッセージのパーソナライズ機能を検証したりできます。 シードアドレスはこの配信に関連付けられており、その他の配信に利用することはできません。

1. トランザクションメッセージテンプレートで「**[!UICONTROL シードアドレス]**」タブをクリックし、「**[!UICONTROL 追加]**」ボタンをクリックします。

   「追加」ボタンがハイライト表示されたテンプレートの「![&#x200B; シードアドレス」タブ &#x200B;](assets/messagecenter_create_seed_1.png)

1. 後で簡単に選択できるようにラベルを割り当て、シードアドレス（通信チャネルに応じてメールまたは携帯電話）を入力します。

1. 外部識別子を入力します。このオプションのフィールドには、web サイト上のすべてのアプリケーションに共通し、プロファイルを識別するのに利用できるビジネスキー（一意の識別子、名前 + メールなど） を入力することができます。 Adobe Campaign マーケティングデータベースにもこのフィールドが存在する場合、データベース内のプロファイルとイベントを紐付けることができます。

   ラベル、電子メール、外部識別子フィールドが![&#128279;](assets/messagecenter_create_seed_2.png)に入力された シードアドレスダイアログ

1. テストデータを挿入します。 [Campaign Classic v7 ドキュメントのパーソナライゼーションデータの詳細情報](https://experienceleague.adobe.com/ja/docs/campaign-classic/using/transactional-messaging/testing-message-templates#personalization-datal){target="_blank"}

   ![&#x200B; イベントコンテキストのXMLとして書き込まれた、コンテンツセクションのテストデータを含むシードアドレスダイアログ &#x200B;](assets/messagecenter_create_custo_3.png)

1. 「**[!UICONTROL OK]**」をクリックして、シードアドレスの作成を確定します。

1. この手順を繰り返して、必要な数のアドレスを作成します。

   ![&#x200B; シードアドレスのタブには、購入配信テンプレート用に作成された3つのシードアドレスが一覧表示されています](assets/messagecenter_create_seed_6.png)

アドレスを作成したら、プレビューとパーソナライズ機能を利用できます。

<!--
### Add personalization data{#personalization-data}

You can add data in the message template to test transactional message personalization. This will allow you to generate a preview or send a proof. If you install the **Deliverability** module, this data allows you to display a rendering of the messages for various desktop, web or mobile clients.

The purpose of this data is to test your messages before their final delivery. These messages do not coincide with actual data to be processed by Message Center.

However, the XML structure must be identical to that of the event stored in the execution instance, as shown below.

![](assets/messagecenter_create_custo_4.png)

This information enables you to personalize message content using personalization tags.

1. In the message template, click the **[!UICONTROL Seed addresses]** tab.
1. In the event content, enter the test information in XML format.

   ![](assets/messagecenter_create_custo_3.png)
-->

### トランザクションメッセージのプレビュー{#transactional-message-preview}

1 つまたは複数のシードアドレスとメッセージ本文を作成したら、メッセージをプレビューして、パーソナライゼーションを確認することができます。

1. メッセージテンプレートで「**[!UICONTROL プレビュー]**」タブをクリックし、ドロップダウンリストで「**[!UICONTROL シードアドレス]**」を選択します。

   ![&#x200B; パーソナライゼーションのテスト メニューが開き、「シードアドレス」が選択された状態の「プレビュー」タブ &#x200B;](assets/messagecenter_preview_1.png)

1. 作成済みのシードアドレスを選択してパーソナライズされたメッセージを表示します。

   ![&#x200B; シードアドレス選択ダイアログと、パーソナライズされたメッセージの内容を表示するプレビュー](assets/messagecenter_create_seed_7.png)

### 配達確認の送信 {#send-proof}

作成済みのシードアドレスへ配達確認を送信することで、メッセージ配信をテストできます。

配達確認の送信は、配信の場合と同じプロセスでおこないます。

プルーフの詳細については、[&#x200B; プルーフを送信](../send/preview-and-proof.md#proofs-send)してください。

ただし、トランザクションメッセージの配達確認を送信するためには、次の操作が必要です。

* パーソナライズ機能のテストデータを使用して 1 つまたは複数の[シードアドレス](#add-seeds)を作成します
* メッセージコンテンツの作成

配達確認を送信するには：

1. 配信ウィンドウで、「**[!UICONTROL 配達確認を送信]**」ボタンをクリックします。
1. 配信を分析します。
1. エラーを修正し、配信を確認します。

   ![配信の準備が完了したことを示すプルーフダイアログを送信して、「配信を確認」ボタン &#x200B;](assets/messagecenter_send_proof_001.png)

1. シードアドレスにメッセージが配信されたこと、およびそのコンテンツが設定どおりであることを確認します。

   ![下線付きのシードアドレスデータからパーソナライゼーション値を含むプルーフメールを受信しました](assets/messagecenter_send_proof_002.png)

配達確認は、各テンプレートの「**[!UICONTROL 監査]**」タブからアクセスできます。

![送信されたプルーフを一覧表示するテンプレートの「監査」タブ。送信、処理済み、成功数のメッセージが表示されます](assets/messagecenter_send_proof_003.png)

#### [!DNL Campaign Classic] v7 からの移行 {#transition-from-v7}

[Campaign Classic v7 から移行](../start/v7-to-v8.md)する場合は、すべての配信がミッドソーシング（MID）サーバーを経由します。

ただし、トランザクションメッセージテンプレートを作成する場合、テンプレートを正常に使用するために必要なルーティングは、**内部メール配信**&#x200B;です。 このルーティングにより、配達確認を送信できなくなります。

したがって、トランザクションメッセージテンプレートのプルーフを送信するには、ルーティングを内部メール配信から&#x200B;**ミッドソーシングルーティングアカウント**&#x200B;に変更する必要があります。

![&#x200B; ミッドソーシングアカウントを選択したルーティング フィールドと電子メールルーティングを含む配信プロパティの「一般」タブ &#x200B;](assets/messagecenter_send_proof_004.png)

配達確認を送信したら、トランザクションメッセージテンプレートを公開する前に、ルーティングを内部メール配信に戻す必要があります。

## テンプレートの公開 {#publish-message-template}

メッセージテンプレートの作成<!-- on the control instance-->が完了したら公開できます。これにより、リアルタイムイベントとバッチイベントにリンクされたメッセージを送信できます。

<!--
This process will also publish it on all execution instances.

NOTE: When publishing transactional message templates, typology rules are also automatically published on the execution instances.

Publication lets you automatically create two message templates on the execution instances, which will allow you to send messages linked to real-time and batch events.
-->

>[!CAUTION]
>
>テンプレートに変更を加えた場合は、トランザクションメッセージの配信中に変更が有効になるように、必ず再度公開します。

1. ツリーの **[!UICONTROL Message Center／トランザクションメッセージテンプレート]**&#x200B;フォルダーに移動します。
1. 公開するテンプレートを選択します。<!--on your execution instances-->
1. 「**[!UICONTROL 公開]**」をクリックします。

   ![公開をクリックした後、プロセスが完了し、公開のログが記録されたテンプレートダイアログを公開する](assets/messagecenter_publish_template.png)

公開が完了すると、**[!UICONTROL 管理／実稼働環境／Message Center の実行／デフォルト／トランザクションメッセージテンプレート]**&#x200B;フォルダー内に、バッチおよびリアルタイムタイプのイベントに適用されるメッセージテンプレートの両方が作成されます。

![&#x200B; リスト内の公開されたテンプレートと、Message Center実行フォルダー内にデプロイされた2つのテンプレート &#x200B;](assets/messagecenter_deployed_model.png)

テンプレートが公開され、対応するイベントがトリガーされた場合、Adobe Campaign<!--execution instance--> はイベントを受け取り、トランザクションテンプレートにリンクし、対応するトランザクションメッセージを各受信者に送信します。

<!--
>[!NOTE]
>
>If you replace an existing field of the transactional message template, such as the sender address, with an empty value, the corresponding field on the execution instance(s) will not be updated once the transactional message is published again. It will still contain the previous value.
>
>However, if you add a non-empty value, the corresponding field will be updated as usual after the next publication.
-->

## テンプレートの非公開

メッセージテンプレートが公開された後 <!--on the execution instances-->、非公開にすることができます。

* 実際、対応するイベントがトリガーされた場合、公開済みのテンプレートは引き続き呼び出すことができます。メッセージテンプレートを使用しなくなった場合は、非公開にすることをお勧めします。 これは、不要なトランザクションメッセージを誤って送信するのを避けるためです。

  例えば、クリスマスキャンペーンにのみ使用するメッセージテンプレートを公開したとします。 クリスマス期間が終わったらテンプレートを非公開にして、来年の同時期に再度パブリッシュすることができます。

* また、ステータスが「**[!UICONTROL パブリッシュ済み]**」のトランザクションメッセージテンプレートは削除できません。 最初にテンプレートを非公開にする必要があります。

トランザクションメッセージテンプレートを非公開にするには、次の手順に従います。

1. **[!UICONTROL Message Center／トランザクションメッセージテンプレート]**&#x200B;フォルダーを参照します。
1. 非公開にするテンプレートを選択します。
1. 「**[!UICONTROL 非公開にする]**」をクリックします。
1. 「**[!UICONTROL 開始]**」をクリックします。

![公開されたテンプレートの「非公開」ボタンから開いた「開始」ボタンを使用して、テンプレートダイアログを非公開にする](assets/message-center-unpublish.png)

トランザクションメッセージテンプレートのステータスが「**[!UICONTROL パブリッシュ済み]**」から「**[!UICONTROL 編集中]**」に変わります。

非公開にした後は、以下のようになります。

* 両方のメッセージテンプレート（バッチイベントとリアルタイムタイプのイベントに適用）が削除されます<!-- from each execution instance-->。

  これらのテンプレートが、**[!UICONTROL 管理／プロダクション／Message Center の実行／デフォルト／トランザクションメッセージテンプレート]**&#x200B;フォルダーに表示されなくなりました。

* テンプレートを非公開にした後は、削除できます<!-- from the control instance-->。

  これを行うには、リストから選択し、画面の右上にある「**[!UICONTROL 削除]**」ボタンをクリックします。
