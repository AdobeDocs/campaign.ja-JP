---
title: Campaign と X（Twitter）の連携
description: Campaign 環境を X（旧 Twitter）と統合する方法を学ぶ
role: User, Admin
feature: Social Marketing
level: Beginner, Intermediate
exl-id: 5523217a-b95f-4639-b941-52eb7d5a0203
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/7Vd-T9MF-QnXjdkZJe0m0Z0r5n2HL3uWC3Md2C0lZAU'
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
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: c35aa8ae-39a1-5077-a11b-97cb512e4004
    internal-label: Social Marketing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1266'
ht-degree: 77%
---
# Campaign と X（Twitter）の連携 {#tw-ac-ovv}

>[!BEGINSHADEBOX]

**このページで：** X開発者アカウントとアプリケーションを設定し、CampaignでTwitter サービスを作成し、X アカウントを同期して、メッセージを投稿し、フォロワーにダイレクトメッセージを送信する方法を説明します。

>[!ENDSHADEBOX]

この&#x200B;**ソーシャルネットワーク管理（ソーシャルマーケティング）**&#x200B;モジュールを使用すると、X（旧 Twitter）を介して顧客とやり取りできます。 この機能を使用すると、次のことができます。

* メッセージの投稿と DM の送信 - Adobe Campaign ソーシャルマーケティングを使用すると、X でメッセージを投稿できます。また、すべてのフォロワーにダイレクトメッセージを送信することもできます。

* 新しい連絡先の収集 - Adobe Campaign ソーシャルマーケティングを使用すると、新しい連絡先を簡単に取得できます。ユーザーに連絡して、プロファイル情報を共有してよいか尋ねます。 ユーザーが同意すると、Adobe Campaign で情報が自動的に収集されます。これにより、キャンペーンのターゲティングを実行し、可能であればクロスチャネル戦略も導入できます。


>[!NOTE]
>
>Managed Cloud Services ユーザーとして Campaign を X に接続する場合は、[アドビにお問い合わせ](../start/campaign-faq-comprehensive.md#support)ください。この&#x200B;**ソーシャルネットワーク管理（ソーシャルマーケティング）**&#x200B;アドオンは、専用パッケージを通じてお使いの環境にインストールし、Twitter 外部アカウントを設定する必要があります。


X アカウントにツイートを投稿するように Adobe Campaign を設定するには、これらのアカウントの Adobe Campaign への書き込みアクセス権をデリゲートします。 そのためには、次の手順を実行する必要があります。

1. X アカウントを作成し、開発者アカウントにサインアップします。 [詳細情報](#dev-account)
1. （オプション）配達確認を送信するためのテスト用 X アカウントを作成します。 [詳細情報](#tw-test-account)
1. X アプリケーション（X アカウントごとに1つのアプリケーション）を作成します。 [詳細情報](#create-an-app-on-twitter)
1. **[!UICONTROL Twitter]** の新しいサービス（X アカウントごとに 1 つのサービス）を作成します。 [詳細情報](#create-tw-service)
1. X アカウントを Campaign と同期します。 [詳細情報](#synchro-tw-accounts)

## X 開発者アカウント {#dev-account}

この統合を開始するには、[Xの開発者アカウント &#x200B;](https://developer.twitter.com){target="_blank"}にサインアップする必要があります。

Campaign は、X API の 1.1 バージョンを使用します。 これを使用するには、開発者ポータル経由で管理者特権でのアクセス権を申請する必要があります。 X の昇格アクセスについて詳しくは、[このページ](https://developer.twitter.com/en/portal/products/elevated){target="_blank"}を参照してください。

## X でのアプリケーションの作成 {#create-an-app-on-twitter}

昇格されたアクセス権が付与されたら、X アプリケーションを作成して、Adobe CampaignがX アカウントに投稿を作成できるようにします。 これを行うには、次の手順に従います。

1. X アカウントにログオンします。
1. [X 開発者ポータル](https://developer.twitter.com/en/apps){target="_blank"}に接続します。
1. 「**アプリの作成**」を選択します。
1. X アシスタントの指示に従ってプロセスを進めます。
1. Adobe Campaignがアカウントに投稿を作成できるようにするには、アプリの「ユーザー認証の設定」セクションで&#x200B;**アプリの権限**&#x200B;を編集します。 「**読み取り、書き込み、ダイレクトメッセージ**」を選択します。

   読み取りと書き込みおよびダイレクトメッセージを選択した![&#x200B; アプリの権限](assets/tw-permissions.png)

1. 「**アプリのタイプ**」セクションで、「**Web アプリ、自動アプリまたはボット**」を選択します。 「**コールバック URL**」フィールドを空のままにして、設定を保存できます。

   ![Web アプリ、自動アプリまたはボットを機密クライアントとして選択したアプリの種類](assets/tw-app-type.png)

1. アプリのダッシュボードに戻り、アプリを選択し、「**キーとトークン**」タブを参照します。 **アクセストークンと秘密鍵**&#x200B;の下に、**読み取り、書き込み、ダイレクト メッセージ**&#x200B;権限が記載されていない場合は、アプリのトークンと秘密鍵を再生成する必要があります。 すべてのキーとトークンは、作成時に保存する必要があります。 これらは、Campaign の Twitter サービスを設定するために必要になります。

   ![読み取り、書き込み、ダイレクトメッセージの権限で作成されたアクセストークンと秘密鍵を示す認証トークン &#x200B;](assets/tw-permissions-check.png)


>[!NOTE]
>
>X アカウントごとに 1 つのアプリケーションが必要です。 その結果、別のテストアプリケーションを作成し、配達確認をテストアカウントに送信する必要があります。
>

## Campaign での Twitter サービスの作成 {#create-tw-service}

Campaign インスタンスを X アカウントにリンクするには、**Twitter** サービスを作成し、Campaign への書き込みアクセス権をデリゲートします。

>[!CAUTION]
>
>X アカウントごとに 1 つの **Twitter** サービスを作成します。 その際、別のテストサービスを作成し、配達確認を[テストアカウント](#tw-test-account)に送信する必要があります。
>
>各 **Twitter** サービスも、アドビがミッドソーシング（MID）インスタンスで作成する必要があります。 環境の設定については、アドビ担当者にお問い合わせください。
>

設定を入力するには、Adobe Campaign クライアントコンソールとX アプリの両方の権限にアクセスする必要があります。

1. **Adobe Campaign** で、「**[!UICONTROL プロファイルとターゲット]**」タブを参照し、「**[!UICONTROL サービスと購読]**」リンクを選択します。
1. 新しいサービスを作成します。
1. **[!UICONTROL Twitter]** タイプを選択します。
1. サービスのラベルおよび内部名を入力します。

   >[!CAUTION]
   >
   >サービスの&#x200B;**[!UICONTROL 内部名]**&#x200B;は、X アカウントとまったく同じ名前である必要があります。
   >

1. デフォルトでは、フォロワーは&#x200B;**[!UICONTROL 訪問者]**&#x200B;フォルダーに保存されます。 「**[!UICONTROL 訪問者フォルダー]**」フィールドから別の場所を選択します。 [詳細情報](../send/twitter.md#direct-tw-messages)

   ![&#x200B; ラベル、電子メールの種類、訪問者フォルダー、OAuth コンシューマーおよびアクセストークンのフィールドを含む、利用可能な新しいオファーのサービス提供フォーム &#x200B;](assets/tw-service-in-ac.png)

   >[!NOTE]
   >
   >この「**[!UICONTROL 購読を同期]**」オプションはデフォルトで有効になっています。このオプションは、X のフォロワーのリストを自動的に復元し、[ダイレクトメッセージを送信](../send/twitter.md#direct-tw-messages)できるようにします。 同期は[専用のテクニカルワークフロー](#synchro-tw-accounts)によって実行されます。

1. X アプリから、「**API Key**」フィールドと「**[API Key Secret]**」フィールドの内容をコピーして、Campaign **Twitter** サービスの「**[!UICONTROL Consumer key]**」フィールドと「**[!UICONTROL Consumer secret]**」フィールドにペーストします。

1. X アプリから、「**アクセストークン**」フィールドと「**アクセストークン秘密鍵**」フィールドの内容をコピーし、Campaign **Twitter** サービスの「**[!UICONTROL アクセストークン]**」フィールドと「**[!UICONTROL アクセストークン秘密鍵]**」フィールドにペーストします。

1. Campaign クライアントコンソールで、「**[!UICONTROL 保存]**」をクリックします。 これで、書き込みアクセス権が Adobe Campaign にデリゲートされました。

設定を確認するには、次の操作を実行します。

* 作成したばかりの **Twitter** サービスを編集します。
* 「**[!UICONTROL Twitter ページ]**」タブを参照します。Twitter アカウントが表示されます。
  リンクされたJane Marge アカウントを表示するAdobe Campaign コンソールの「サービス」の「![Twitter ページ」タブ &#x200B;](assets/tw-page.png)

## X アカウントの同期 {#synchro-tw-accounts}

Campaign と X 間の同期は、専用のテクニカルワークフローで管理されます。 これらのワークフローは、**[!UICONTROL 管理／プロダクション／テクニカルワークフロー／ソーシャルネットワーク管理]**&#x200B;フォルダーに格納されます。

デフォルトでは停止します。**ソーシャルマーケティング** モジュールの使用を開始する際には、手動で開始する必要があります。

**[!UICONTROL Twitter アカウントの同期]**&#x200B;テクニカルワークフローは、Adobe Campaign で X アカウントを同期します。 このワークフローは、X のフォロワーのリストを復元して、ダイレクトメッセージを送信できるようにします。 [詳細情報](../send/twitter.md#direct-tw-messages)

デフォルトでは、このワークフローは毎週木曜日の午前7:30にトリガーされます。 「**[!UICONTROL 保留中のタスクを今すぐ実行]**」オプションを使用して、この統合の実装時にいつでもワークフローを開始できます。  スケジューラーを編集して、ワークフローのトリガー頻度を変更することもできます。 詳しくは、[&#x200B; スケジューラーアクティビティの設定](../../automation/workflow/scheduler.md#configuring-scheduler-activity)を参照してください。

>[!CAUTION]
>
>X サブスクライバーのリストを復元するには、アカウントにリンクされたサービスに対して、「**[!UICONTROL Twitter アカウントの同期]**」オプションをオンにする必要があります。 [詳細情報](#create-tw-service)

フォロワーは、「訪問者」という特定のテーブルに格納されます。 X フォロワーのリストを表示するには、**[!UICONTROL プロファイルとターゲット／訪問者]**&#x200B;を参照します。

Adobe Campaign は、各フォロワーについて以下の情報を格納します。

* **[!UICONTROL 接触チャネル]**：Twitter
* **[!UICONTROL 外部 ID]**：ユーザー識別子
* **[!UICONTROL ユーザー名]**：ユーザーのアカウント名
* **[!UICONTROL フルネーム]**：ユーザーの名前
* **[!UICONTROL 友人の数]**：フォロワー数
* **[!UICONTROL 確認済み]**：ユーザーが検証済みの Twitter アカウントを持っているかを示すフィールド

設定が完了したら、X アカウントで投稿を作成し、フォロワーにダイレクトメッセージを送信できます。 [詳細情報](../send/twitter.md)

## X でのテストアカウントの作成 {#tw-test-account}

X アカウントに加えて、[&#x200B; ツイートプルーフ &#x200B;](../send/twitter.md)の送信に使用できるプライベート X アカウントを作成します。 これを行うには、次の手順に従います。

1. 新しい X アカウントを作成します。
1. そのアカウントの&#x200B;**設定**&#x200B;にアクセスします。
1. 「**プライバシーと安全性**」および「**オーディエンスとタグ付け**」を参照し、「**投稿を保護**」オプションをオンにします。 投稿やその他のアカウント情報は、フォロワーにのみ表示されます。

![X設定「投稿を保護」オプションを選択したオーディエンス、メディア、およびタグ付けページ &#x200B;](assets/do-not-localize/social_tw_test_page.png)

前述のように、このテストアカウントで動作するよう X アプリと Campaign サービスを設定します。
