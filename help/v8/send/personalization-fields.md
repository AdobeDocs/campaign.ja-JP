---
title: パーソナライゼーションフィールドの追加
description: メッセージコンテンツにパーソナライゼーションデータを挿入する方法を学ぶ
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 14a741dd-794e-4760-bfa3-bafbe993a3f7
TQID: 'https://experienceleague.adobe.com/9TZEv5GZwgyl5SJkod5GRaWGgMJMls3iNSVqE09BT7M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '373'
ht-degree: 90%
---
# パーソナライゼーションフィールドの追加{#personalization-fields}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、パーソナライズされたコンテンツを1対1で配信できるように、パーソナライゼーションタグの構文の記述、パーソナライゼーションフィールドの挿入、メールの件名と本文のパーソナライズ方法について説明します。

>[!ENDSHADEBOX]

パーソナライゼーションフィールドを使用して、各受信者に設定したルールに基づいて、1 対 1 でパーソナライズされたコンテンツを配信します。

パーソナライゼーションフィールドは、特定の受信者に対する配信をパーソナライズする際に使用される単一のデータフィールド参照です。 実際のデータ値は、配信分析フェーズで挿入されます。

![メッセージのパーソナライゼーションのサンプル](assets/perso-name-sample.png)

## 構文

パーソナライゼーションタグでは、常に `<%=table.field%>` 構文を使用します。

例えば、受信者テーブルに格納されている受信者の名前を挿入するには、パーソナライゼーションフィールドで `<%= recipient.lastName %>` 構文を使用します。

>[!CAUTION]
>
>パーソナライゼーションフィールドのコンテンツは、1024 文字以内にする必要があります。

## パーソナライゼーションフィールドの挿入 {#insert-a-personalization-field}

パーソナライゼーションフィールドを挿入するには、ヘッダー、件名、メッセージ本文のフィールドからアクセスできるドロップダウンアイコンをクリックします。

![パーソナライゼーションフィールドの挿入](assets/perso-field-insert.png)

パーソナライゼーションフィールドが挿入され、Adobe Campaign で解釈される準備が整います。メッセージの準備中に、フィールドは所定の受信者の値に置き換えられます。

![メールのパーソナライゼーションフィールド](assets/perso-fields-in-msg.png)

この置き換えは、「**[!UICONTROL プレビュー]**」タブでテストできます。

<!--Learn more about message preview in [this page]().-->

## ユースケース：メールの件名のパーソナライズ {#personalization-fields-uc}

以下のユースケースでは、メールの件名と本文を受信者データでパーソナライズする方法を説明します。

1. 新しい配信を作成するか、既存のメール配信を開きます。
1. **[!UICONTROL 件名]**&#x200B;リンクを参照して、メッセージの件名を編集します。
1. 「**Special offer for**」と入力し、ツールバーのボタンを使用してパーソナライゼーションフィールドを挿入します。 **[!UICONTROL 受信者／タイトル]**&#x200B;を選択します。
1. 受信者の名前を挿入する操作を繰り返します。 各パーソナライゼーションフィールド間にはスペースを挿入します。
1. 「**[!UICONTROL OK]**」をクリックして検証します。
1. メッセージ本文にパーソナライゼーションを挿入します。 そのためには、メッセージコンテンツをクリックし、フィールド挿入ボタンをクリックします。
1. **[!UICONTROL 受信者／その他]**&#x200B;を選択します。
1. 表示する情報を含んだフィールドを選択し、「**[!UICONTROL OK]**」をクリックします。
1. 「**[!UICONTROL プレビュー]**」タブをクリックすると、パーソナライゼーションの結果が表示されます。 受信者に応じたメッセージを表示するには、受信者を選択する必要があります。



## チュートリアルビデオ {#personalization-field-video}

次のビデオでは、パーソナライゼーションフィールドをメール配信の件名とコンテンツに追加する方法について説明します。

>[!VIDEO](https://video.tv.adobe.com/v/27465?captions=jpn&quality=12)
