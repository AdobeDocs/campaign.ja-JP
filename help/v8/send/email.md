---
title: Adobe Campaign を使用したメール送信
description: Adobe Campaign でのメールの基本を学びます。 パーソナライズされたメールをターゲット母集団に送信します。
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 97dcd0e0-db5b-45a4-96af-817e49f6cb64
TQID: 'https://experienceleague.adobe.com/4G6e5TId0jxkIt2p6uFpMVBNpz3WnIQSptcnvAarpDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '753'
ht-degree: 69%
---
# メールのデザインと送信

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、パーソナライズされたデータ、追跡されたリンク、ミラーページを使用してメール配信を作成し、テストおよび検証して、ターゲット母集団にパーソナライズされたメールを送信できるようにする方法を説明します。

>[!ENDSHADEBOX]

Adobe Campaign を使用すると、メール配信を作成して、パーソナライズされたメールをターゲット母集団に送信できます。 [詳細情報](../send/send.md)

>[!NOTE]
>
>個別にカスタマイズされた魅力的なメールを作成するには、[Web ユーザーインターフェイス](../start/campaign-ui.md#ac-web-ui)を参照してください。 Adobe Campaign には、直感的なドラッグ＆ドロップインターフェイスである E メールデザイナーが搭載されており、すべてのメールのあらゆるメールコンテンツのデザインと微調整に対応できます。


[最初の配信を作成する](../start/create-message.md)で、配信を作成および設定するための主な手順を説明します。

## メール配信の作成

その他の顧客体験と一貫する、パーソナライズされた関連性の高いメールを作成します。

![件名、HTML コンテンツ、トラッキング対象URLのリストが表示されたメール配信エディター](assets/new-email-content.png)


次の例では、パーソナライズされたデータ、外部 URL へのリンク、ミラーページへのリンクを含むメール配信を Adobe Campaign でデザインする手順を説明します。

1. **配信の作成**

   新しい配信を作成するには、「**Campaign**」タブで「**配信**」、既存の配信リストの上にある「**作成**」ボタンの順にクリックします。

   ![配信ノードと「作成」ボタンがハイライト表示されたキャンペーン タブの配信リスト &#x200B;](assets/delivery_step_1.png)

1. **テンプレートの選択**

   配信テンプレートを選択して、配信に名前を付けます。 この名前は、Adobe Campaign コンソールのユーザーにのみ表示され、受信者には表示されません。ただし、この見出しは、配信のリストに表示されます。 「**[!UICONTROL 続行]**」をクリックします。

   ![&#x200B; メール配信テンプレートが選択され、ラベルが入力された新しい配信ダイアログ、次に続行](assets/dce_delivery_model.png)

1. **コンテンツの読み込み**

   「**ソース**」タブをクリックして、HTML コンテンツを貼り付けます。

   ![Source タブを開いたメール配信エディターで、貼り付けるHTML コードが表示されている](assets/paste-content.png)

   >[!NOTE]
   >
   >パフォーマンスの問題を回避するために、メールに含める画像のサイズは 100 KB 以下にする必要があります。

1. **メッセージのパーソナライズ**

   * 受信者の氏名の追加

     メッセージの内容に対象のプロファイルの姓名を挿入するには、挿入したい場所にカーソルを置き、ツールバーの最後のアイコンをクリックしてから、「**[!UICONTROL 含める]**」をクリックし「**[!UICONTROL 挨拶]**」を選択します。

     電子メールのHTML コンテンツで「含める」から「挨拶」を選択した![Personalization メニュー](assets/include-greetings.png)

     「プレビュー」タブで受信者を選択し、パーソナライゼーションを確認します。

     ![受信者が選択され、パーソナライズされた挨拶がメールのテキストで強調表示されたプレビュータブ &#x200B;](assets/perso-check.png)

     パーソナライゼーションオプションについて詳しくは、[&#x200B; パーソナライゼーションの基本を学ぶ](personalize.md)を参照してください。

   * トラッキングリンクの挿入

     画像やテキストを使用して配信の受信者を外部アドレスに誘導するには、画像やテキストを選択し、ツールバーの「**[!UICONTROL リンクを追加]**」アイコンをクリックします。

     **https://www.myURL.com** の形式で「**URL**」フィールドにリンクの URL を入力し、確認します。

     ![選択したテキストにURLを入力し、「追加」ボタンを押すハイパーテキストリンクダイアログ &#x200B;](assets/add-a-link.png)

   * ミラーページの追加

     受信者が web ブラウザーで配信コンテンツを表示できるようにするには、メッセージの[ミラーページ](mirror-page.md)へのリンクを追加します。

     リンクを挿入したい位置にカーソルを置き、ツールバーの最後のアイコンをクリックして、「**[!UICONTROL 含める]**」をクリックし「**[!UICONTROL ミラーページへのリンク]**」を選択します。

     ミラーページの管理について詳しくは、[&#x200B; ミラーページへのリンクを追加](mirror-page.md#link-to-mirror-page)を参照してください。

1. BCC アドレスへのメッセージのコピーの送信、メッセージ形式の変更、特定のエンコーディングの設定など、メールに追加のパラメーターを定義できます。詳しくは、[Adobe Campaignの電子メールパラメーター](email-parameters.md)を参照してください。

1. コンテンツの準備が整ったら「**保存**」をクリックします。すると、配信のリストの&#x200B;**[!UICONTROL キャンペーン／「配信」]**&#x200B;タブにコンテンツが表示されます。

最初のメール配信の準備が整いました。 次に、オーディエンスを定義し、配信を検証して送信する必要があります。

メールコンテンツをインポートするワークフローの作成方法について詳しくは、この[ユースケース](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html?lang=ja){target="_blank"}を参照してください。

>[!MORELIKETHIS]
>
>* [配信の作成](../start/create-message.md)
>* [メールテンプレートの作成と使用](create-templates.md)
>* [メールのオーディエンスの選択](../audiences/gs-audiences.md)
>* [配信の検証と配達確認の送信](preview-and-proof.md)
>* [配信の設定と送信](configure-and-send.md)
>* [配信のベストプラクティス](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/delivery-best-practices.html?lang=ja){target="_blank"}

## メールのテストと検証

Campaign では、メールをオーディエンスに送信する前にテストと検証を実施できる方法がいくつかあります。 [電子メールのプレビューとテスト &#x200B;](../send/preview-and-proof.md)で、電子メールのコンテンツをプレビューおよびテストする方法について説明します。

以下を行うことができます。

* [配達確認の送信](preview-and-proof.md)
* [シードアドレスの追加](../audiences/test-profiles.md)
* [配信分析ログの確認](delivery-analysis.md)

