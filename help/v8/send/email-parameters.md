---
title: Adobe Campaign のメールパラメーター
description: Adobe Campaign のメール配信に固有のオプションと設定について説明します。
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: ad75f01e-2c6c-4607-b15a-8870d399002a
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1131'
ht-degree: 53%
---
# メールパラメーター {#email-parameters}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、レピュテーションを保護しながら、特殊文字を適切に表示し、苦情率を下げることができるように、メッセージ形式の選択、文字エンコーディングの設定、ワンクリックでリスト登録解除を有効にする方法について説明します。

>[!ENDSHADEBOX]

この節では、メール配信に固有の配信プロパティで使用できるオプションとパラメーターについて説明します。

## BCC でのメールの使用 {#email-bcc}

プラットフォームから送信されたメールのコピーを保持するように Adobe Campaign を設定できます。 このオプションについては、[&#x200B; メッセージのコピーをBCC アドレスに送信](email-bcc.md)で詳しく説明しています。

## メッセージ形式の選択 {#selecting-message-formats}

送信されるメールメッセージの形式は変更できます。 変更するには、配信プロパティを編集し、「**[!UICONTROL 配信]**」タブをクリックします。

メール形式セクションがハイライト表示され、3つの形式オプションが表示された配信プロパティの![配信タブ &#x200B;](assets/email-message-format.png)

ウィンドウ下部のセクションで、メールの形式を選択します。

* **[!UICONTROL 受信者の環境設定を使用]**（デフォルトのモード）

  メッセージの形式は、受信者のプロファイルに格納されたデータに従って定義され、デフォルトでは「**[!UICONTROL メールフォーマット]**」フィールド（@emailFormat）に保存されます。 受信者が特定の形式でメッセージを受信することを希望していれば、メッセージはその形式で送信されます。 このフィールドに何も入力されていない場合は、マルチパート／オルタナティブメッセージが送信されます（以下を参照）。

* **[!UICONTROL 受信者のメールクライアントに最適なフォーマットを選択させる]**

  テキスト形式と HTML 形式の両方を含んだメッセージが送信されます。 受信時に表示されるメッセージ形式は、受信者のメールソフトウェアの設定に応じて切り替わります（マルチパート／オルタナティブ）。

  >[!IMPORTANT]
  >
  >このオプションを指定すると、両方のバージョンのドキュメントがメッセージに含められます。 したがって、メッセージサイズが大きくなるので、配信のスループットが低下します。

* **[!UICONTROL すべてのメッセージをテキストフォーマットで送信]**

  メッセージはテキスト形式で送信されます。 HTML 形式は送信されませんが、受信者がメッセージをクリックした場合にのみ表示されるミラーページに使用されます。

<!--
>[!NOTE]
>
>For more on defining the email content, see [this section]().
-->

## 文字エンコーディングの設定 {#character-encoding}

配信パラメーターの「**[!UICONTROL SMTP]**」タブで、「**[!UICONTROL 文字エンコーディング]**」セクションを使用して特定のエンコードを設定できます。

デフォルトのエンコードは UTF-8 です。 一部の受信者のメールプロバイダーが UTF-8 規格のエンコーディングをサポートしていない場合、メールの受信者に対して特殊文字を適切に表示するために特定のエンコーディングを設定する必要があります。

例えば、日本語の文字を含むメールを送信するとします。 すべての文字が日本の受信者に正しく表示されるようにするには、標準の UTF-8 ではなく、日本語文字をサポートするエンコーディングを使用します。

そのためには、「**[!UICONTROL 文字エンコーディング]**」セクションの「**[!UICONTROL メッセージに使用されているエンコーディングを強制]**」オプションを選択し、表示されるドロップダウンリストからエンコーディングを選択します。

![&#x200B; メッセージに使用するエンコーディングを強制的に選択し、エンコーディングドロップダウンリストを開いた状態のSMTP タブ &#x200B;](assets/email-smtp-encoding.png)

## バウンスメールの管理 {#managing-bounce-emails}

配信プロパティの「**[!UICONTROL SMTP]**」タブでは、バウンスメール管理を設定することもできます。

* **[!UICONTROL エラーアドレス]**：デフォルトでは、バウンスメールはプラットフォームのデフォルトエラーボックスに受信されますが、配信用の専用エラーアドレスを定義することもできます。

* **[!UICONTROL バウンスアドレス]**：未処理のバウンスメールの転送先となる別のアドレスを定義することもできます。 このアドレスを使用すると、メールがアプリケーションによって自動的に選定されなかった場合のバウンスの理由を調査できます。

各フィールドは、専用のアイコンを使用してパーソナライズできます。 パーソナライゼーションフィールドについて詳しくは、[&#x200B; パーソナライゼーションフィールドを追加](personalization-fields.md)を参照してください。

![&#x200B; バウンスメールのセクションが強調表示されたSMTP タブ：「アドレスにエラー」フィールドと「バウンスアドレス」フィールド &#x200B;](assets/email-smtp-bounce.png)

バウンスメール管理について詳しくは、[&#x200B; バウンスメールの選定](delivery-failures.md#bounce-mail-qualification)を参照してください。

## ワンクリックでリスト登録解除を有効にする {#one-click-list-unsubscribe}

ワンクリックのリスト登録解除URLは、メール送信者情報の横に表示されるリンクまたはボタンです。これにより、受信者は、ワンクリックですばやくメーリングリストをオプトアウトできます。<!--[Learn more](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations.html?lang=ja#list-unsubscribe){target="_blank"}-->

ISPのメールインターフェイスに&#x200B;**登録解除** リンクとして表示されます。 例：

![送信者アドレスの横に登録解除リンクが表示された電子メールクライアントの送信者行](assets/email-list-unsubscribe-example.png)

最適な配信品質の管理を確保するには、List-Unsubscribeという名前のSMTP ヘッダーを追加する必要があり、「迷惑メールとして報告」アイコンの代わりに使用できます。 実際、この機能を使用することで、苦情率を低減し、レピュテーションの保護に役立ちます。

>[!IMPORTANT]
>
>メールヘッダーにワンクリックの購読解除URLを表示するには、受信者のメールクライアントがこの機能をサポートしている必要があります。

この機能を有効にするには、配信プロパティの「**[!UICONTROL SMTP]**」タブで「**[!UICONTROL ワンクリック リスト購読解除ヘッダーの追加]**」オプションを選択します。

>[!NOTE]
>
>このオプションは、デフォルトでは有効になっています。

ワンクリックでリストから登録解除セクションと、デフォルトで選択されたヘッダーオプションを含む![SMTP タブ &#x200B;](assets/email-smtp-list-unsubscribe.png)

<!--
>[!WARNING]
>
>If you uncheck this option in the delivery template, it will still be enabled by default in the deliveries created from this template. You need to enable the option again at the delivery level.
-->

メールクライアントと、オプトアウトを実行するために使用している方法に応じて、メールヘッダーの「**購読解除**」リンクをクリックすると、次の影響を受ける可能性があります。

* メールクライアントが&#x200B;**ワンクリック** リスト登録解除メソッドを使用している場合、受信者は直接オプトアウトされます。

  >[!NOTE]
  >
  >GoogleやYahoo！などの主要なISP 送信者は&#x200B;**ワンクリック リスト登録解除**&#x200B;に準拠する必要があります。

* メールクライアントがOne-Click List-Unsubscribeをサポートしていない場合でも、**&quot;mailto&quot;** List-Unsubscribe メソッドを使用できます。このメソッドは、メールヘッダーで指定された登録解除アドレスに事前入力されたメールを送信します。

  ヘッダーでアドレスを明示的に設定するか、デプロイメントウィザードで設定できる動的アドレス（例：&lt;%=errorAddress%>、またはオプション &#39;NmsEmail_DefaultErrorAddr&#39;を使用）を使用できます。

>[!NOTE]
>
>[One-Click List-Unsubscribe](https://experienceleague.adobe.com/ja/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations?lang=en#one-click-list-unsubscribe){target="_blank"}および[&quot;mailto&quot; List-Unsubscribe](https://experienceleague.adobe.com/ja/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations?lang=en#mailto-list-unsubscribe){target="_blank"} メソッドを手動で設定することもできます。 詳細な手順については、Experience Cloud [配信品質のベストプラクティスガイド &#x200B;](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations.html?lang=ja#list-unsubscribe){target="_blank"}を参照してください。


## SMTP ヘッダーの追加 {#adding-smtp-headers}

配信には SMTP ヘッダーを追加できます。 そのためには、配信の「**[!UICONTROL SMTP]**」タブの関連するセクションを使用します。

このウィンドウで入力するスクリプトは、**name:value** の形式で 1 行ごとに 1 つのヘッダーを参照する必要があります。

値は必要に応じて自動的にエンコードされます。

>[!IMPORTANT]
>
>スクリプトを追加すると、挿入する SMTP ヘッダーを追加できます。これは高度な知識を持つユーザー向けに用意されています。
>
>スクリプトの構文は、このコンテンツタイプの要件を満たしている必要があります（不要なスペースや空行を含まないなど）。

名前:value形式![&#128279;](assets/email-smtp-headers.png)を使用して、追加のSMTP ヘッダースクリプト領域がハイライト表示されたSMTP タブ


## ミラーページの生成 {#generating-mirror-page}

ミラーページは、web ブラウザーでオンラインアクセス可能な HTML ページです。 そのコンテンツはメールと同一です。 これは、受信者がインボックスでメールを表示しようとする際に、レンダリングの問題や破損した画像が発生した場合に役立ちます。

ミラーページへのリンクを挿入する方法については、[&#x200B; ミラーページへのリンクを追加](mirror-page.md)を参照してください
