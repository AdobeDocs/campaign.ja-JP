---
product: campaign
title: インバウンドメール
description: インバウンドメールワークフローアクティビティの詳細を説明します
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 6cc2c415-1886-4f31-8020-dbaf97a3cc43
TQID: 'https://experienceleague.adobe.com/5Kmhzi-ZkvEhkzJr6LGk-wPo8EPWsbUOjHwPymcNGtA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '449'
ht-degree: 82%
---
# インバウンドメール{#inbound-emails}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、POP3 サーバーのパラメーターを入力し、各メッセージの処理をスクリプト化し、スケジュールと有効期限を設定して、POP3 メールサーバーから電子メール メッセージをダウンロードして処理する方法を説明します。

>[!ENDSHADEBOX]

「**インバウンドメール**」アクティビティでは、POP3 メールサーバーからメールメッセージをダウンロードして処理できます。

![POP3 サーバー、外部アカウント、スクリプトフィールドを使用した受信メールのアクティビティダイアログ &#x200B;](assets/email_rec_edit_1.png)

「**インバウンドメール**」アクティビティの最初のタブで、POP3 サーバーのパラメーターとメール受信時に実行するスクリプトを入力できます。 2 番目のタブではアクティビティのスケジュールを設定でき、3 番目のタブではアクティビティの有効期限を設定できます。

1. **[!UICONTROL インバウンドメール]**

   * **[!UICONTROL 外部アカウントを使用]**

     このオプションが有効化されている場合、ネットワーク接続のパラメーターを入力せずに外部 POP3 アカウントを選択できます。 「**[!UICONTROL 外部アカウント]**」フィールドに、メールサービスの接続に使用する外部 POP3 アカウントを指定します。 このオプションは、「外部アカウントを使用」オプションが有効にされている場合のみ表示されます。

     このオプションを選択しない場合は、次のパラメーターを指定する必要があります。

     POP3 サーバー、POP3 アカウント、パスワードおよびポートのフィールドを含む![POP3 サーバーセクション &#x200B;](assets/email_rec_edit_1b.png)

     * **[!UICONTROL POP3 サーバー]**

       POP3 サーバーの名前

     * **[!UICONTROL POP3 アカウント]**

       ユーザーの名前。

     * **[!UICONTROL パスワード]**

       ユーザーアカウントのパスワード

     * **[!UICONTROL ポート]**

       POP3 接続のポート番号 デフォルトのポート番号は 110 です。

   * **[!UICONTROL メールが処理されたらすぐに停止します]**

     このオプションを設定するとメールが 1 個ずつ処理されます。 このアクティビティは、トランジションを 1 回のみ有効化した後、処理を完了し、未処理の E メールをサーバー上に残します。

1. **[!UICONTROL スクリプト]**

   このスクリプトは、E メールを処理し、メールの内容に応じて様々な処理を実行します。 スクリプトは E メールごとに実行されます。また、E メールに実行される処理（放置または削除）およびアウトバウンドトランジションの有効化を指定できます。

   戻りコードは、次のいずれかの値になります。

   * 1 - サーバーから E メールを削除して、アウトバウンドトランジションを有効化します。
   * 2 - サーバーに E メールを残して、アウトバウンドトランジションを有効化します。
   * 3 - サーバーから E メールを削除します。
   * 4 - サーバーに E メールを残します。

   E メールのコンテンツには、グローバル変数 **[!UICONTROL mailMessage]** からアクセスできます。

1. **[!UICONTROL スケジュール]**

   アクティビティのスケジュールを設定するには、「**[!UICONTROL スケジュール設定]**」タブをクリックして、「**[!UICONTROL プランの実行]**」を選択します。 「**[!UICONTROL 変更]**」ボタンをクリックして、スケジュールを設定します。

   スケジュールの設定は、スケジュール設定アクティビティの場合と同じです。 [スケジューラー](scheduler.md)を参照してください。

1. **[!UICONTROL 有効期限]**

   「**[!UICONTROL 有効期限]**」タブで、有効期限の延長を設定できます。

   ![有効期限の種類リストに遅延と有効期限のオプションが表示された「受信メールの有効期限」タブ &#x200B;](assets/email_rec_edit_3.png)

   有効期限の設定は、スケジュール設定アクティビティの場合と同じです。 [有効期限](define-approvals.md)を参照してください。
