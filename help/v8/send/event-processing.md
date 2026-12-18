---
title: イベントの収集と処理
description: Campaign トランザクションメッセージでイベントを収集して処理する方法を学ぶ
feature: Transactional Messaging
role: User
level: Intermediate
exl-id: c1deb0a1-aeba-4813-b674-a6a164b98b02
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/Vg4aM-iHsB0c8MagdCuYkyseUBaN-T252-Lk9P5klB8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '793'
ht-degree: 77%
---
# イベントの処理 {#event-processing}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、トランザクションメッセージイベントの収集、テンプレートへの転送、イベントステータスの確認、イベントのリサイクルの方法を説明します。これにより、ターゲットとなる各受信者にパーソナライズされたメッセージを配信できます。

>[!ENDSHADEBOX]

トランザクションメッセージのコンテキストでは、イベントは外部の情報システムによって生成され、**[!UICONTROL PushEvent]** および **[!UICONTROL PushEvents]** メソッドを介して Adobe Campaign に送信されます。 これらのメソッドについては、[&#x200B; イベントの説明の理解](event-description.md)で説明しています。

このイベントには、次のようなイベントにリンクされたデータが含まれます。

* その[タイプ](transactional.md#create-event-types)：注文の確認、web サイトでのアカウント作成など、
* メールアドレスまたは電話番号、
* 配信前にトランザクションメッセージをエンリッチメントし、パーソナライズするためのその他の情報：顧客の連絡先情報、メッセージの言語、メールフォーマットなど。

イベントデータの例：

![&#x200B; イベント XMLの例：ctx要素のイベントデータ属性（タイプ、電子メール、オリジン）とパーソナライズされたイベントデータ &#x200B;](assets/mc-event-request.png)

トランザクションメッセージのイベントを処理するには、次の手順を実行インスタンスに適用します。

1. [イベントの収集](#event-collection)
1. [メッセージテンプレートへのイベントの転送](#routing-towards-a-template)
1. パーソナライゼーションデータを使用したイベントのエンリッチメント
1. [配信の実行](delivery-execution.md)
1. リンクされた配信に失敗した[イベントの再利用](#event-recycling)（Adobe Campaign ワークフロー経由）

すべての手順が完了すると、ターゲットの各受信者は、パーソナライズされたメッセージを受信します。

## イベントの収集 {#event-collection}

情報システムが生成したイベントは、次の 2 つのモードを使用して収集できます。

* SOAP メソッドの呼び出しでは、Adobe Campaign 内でイベントをプッシュできます。PushEvent メソッドを使用するとイベントを 1 つずつ送信し、PushEvents メソッドを使用すると複数のイベントを一度に送信します。 [詳細情報](event-description.md)。

* ワークフローの作成では、ファイルのインポートまたは SQL ゲートウェイ経由で [Federated Data Access](../connect/fda.md) モジュールを使用してイベントを回復することができます。

収集したイベントは、テクニカルワークフローによって実行インスタンスのリアルタイムキューとバッチキューに分別され、[メッセージテンプレート](transactional-template.md)にリンクされるのを待つことになります。

実行インスタンス上の![Message Center フォルダー：デフォルト フォルダーの下のリアルタイム イベントとバッチ イベント &#x200B;](assets/mc-event-queues.png)

>[!NOTE]
>
>実行インスタンス上では、**[!UICONTROL リアルタイムイベント]**&#x200B;フォルダーまたは&#x200B;**[!UICONTROL バッチイベント]**&#x200B;フォルダーをビューとして設定しないでください。アクセス権の問題が発生するおそれがあるからです。 フォルダーをビューとして設定する方法について詳しくは、[&#x200B; フォルダーをビューに切り替える](../audiences/folders-and-views.md#turn-a-folder-to-a-view)を参照してください。

## テンプレートへのイベントの転送 {#event-to-template}

メッセージテンプレートが実行インスタンスにパブリッシュされると、2 つのテンプレートが自動的に生成されます。1 つはリアルタイムイベントにリンクし、もう 1 つはバッチイベントにリンクします。

ルーティングの手順では、以下に基づいてイベントを適切なメッセージテンプレートにリンクします。

* イベント自体のプロパティで指定されたイベントタイプ。

  ![&#x200B; イベントタイプ属性がpurchase_order](assets/event-type-sample.png)に設定されたバッチイベント XML

* メッセージテンプレートのプロパティで指定されたイベントタイプ。

  購入とpurchase_def![&#128279;](assets/event-type-select.png)を示すイベントタイプリストを含む メッセージテンプレートウィザード

デフォルトでは、ルーティングは次の情報に基づいておこなわれます。

* イベントタイプ
* 使用するチャネル（デフォルトはメール）
* 公開日に基づく最新の配信テンプレート

## イベントステータスの確認 {#event-statuses}

処理されたすべてのイベントは、**イベント履歴**&#x200B;フォルダーまたはエクスプローラーで単一のビューにグループ化されます。 イベントは、イベントタイプまたは&#x200B;**ステータス**&#x200B;ごとに分類することができます。

可能なステータスは次のとおりです。

* **保留中**

  * 保留中のイベントは、収集されたばかりのイベントで、まだ処理されていないイベントです。 **[!UICONTROL エラー数]**&#x200B;列に値 0 が表示されます。 メールテンプレートはまだリンクされていません。
  * 処理された後、確認でエラーになった保留イベントの場合もあります。 **[!UICONTROL エラー数]**&#x200B;列に 0 以外の値が表示されます。 このイベントが再処理される日付については、**[!UICONTROL 処理リクエスト日]**&#x200B;の列を参照してください。

* **保留中の配信**
イベントが処理され、配信テンプレートがリンクされます。 メールは配信保留となり、標準的な配信処理が適用されます。 詳細を確認するには、該当する配信を開きます。
* **送信済み**、**無視**&#x200B;および&#x200B;**配信エラー**
これらの配信ステータスは、**updateEventsStatus** ワークフローを介して復元されます。 詳細を確認するには、該当する配信を開きます。
* **該当しないイベント**
トランザクション メッセージのルーティング フェーズが失敗しました。 たとえば、Adobe Campaign がこのイベントのテンプレートとなるメールを見つけられなかった場合などです。
* **イベント期限切れ**
送信試行回数の上限に達しました。 このイベントは空とみなされます。

## イベントのリサイクル {#event-recycling}

特定のチャネルでのメッセージ配信に失敗した場合、Adobe Campaign は別のチャネルでメッセージを再送信することができます。 例えば、SMS チャネルでの配信に失敗した場合、メールチャネルを利用してメッセージを再送信します。

これには、ステータスが **Delivery error** であるすべてのイベントを再度作成し、異なるチャネルを割り当てるワークフローを設定する必要があります。

>[!CAUTION]
>
>この手順の実行は、ワークフローを使用する必要があるので、エキスパートユーザー向けの操作となります。 詳しくは、アドビのアカウント担当者にお問い合わせください。
