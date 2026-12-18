---
title: Adobe Campaign を使用したプッシュ通知の送信
description: Campaign におけるプッシュ通知の概要
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: f04c6e0c-f2b9-496a-9697-04ef4c3411ee
TQID: 'https://experienceleague.adobe.com/p2PfMRhMJi7WEDptyTEzpSp6u6WVFjqSvaC9g8Qaq9g'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1271'
ht-degree: 74%
---
# プッシュ通知の作成と送信{#push-notifications-create}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、iOSとAndroidのプッシュ通知を配信テンプレートから作成し、アプリケーション変数値を入力して、通知の動作を定義し、配信をテスト、送信、監視する方法について説明します。

>[!ENDSHADEBOX]

モバイルアプリ配信を使用すると、iOS デバイスや Android デバイスに通知を送信できます。

Adobe Campaign でプッシュ通知の送信を開始する前に、モバイルアプリおよび Adobe Experience Platform のタグに設定と統合が行われていることを確認する必要があります。 [プッシュ設定の詳細情報](push-settings.md)。

>[!CAUTION]
>
>Android Firebase Cloud Messaging（FCM）サービスに対するいくつかの重要な変更を、2024 年にリリースする予定です。このリリースは、Adobe Campaign の実装に影響を与える場合があります。 この変更をサポートするには、Android プッシュメッセージの購読サービス設定を更新する必要がある場合があります。 今すぐ確認し、実行できます。

## 最初のプッシュ通知の作成 {#push-create}

ここでは、iOS および Android の通知の配信に固有な設定について説明します。

>[!IMPORTANT]
>
>[エンタープライズ（FFDA）デプロイメント](../architecture/enterprise-deployment.md)のコンテキストでは、モバイル登録が&#x200B;**非同期**&#x200B;で行われるようになりました。 [詳細情報](../architecture/staging.md)


新しい配信を作成するには、「**[!UICONTROL Campaign]**」タブで「**[!UICONTROL 配信]**」、既存の配信リストの上にある「**[!UICONTROL 作成]**」ボタンの順にクリックします。

![配信リンクがハイライト表示され、作成ボタンに矢印が表示されたキャンペーン タブの配信リスト &#x200B;](assets/delivery_step_1.png)


デフォルトでは、Adobe Campaign には 2 つの配信テンプレート（iOS 用と Android 用）が用意されています。 これらを複製して、独自の設定を定義できます。 以下に、これらのテンプレートに基づいてプッシュ配信を設定する手順を説明します。

>[!BEGINTABS]

>[!TAB iOS]

iOS デバイスで通知を送信するには、次の手順に従います。

1. 「**[!UICONTROL iOS 配信]**」配信テンプレートを選択します。

   ![続行](assets/push_ios_1.png)をクリックする前に、iOS（ios）で配信を選択した配信テンプレートリスト

1. 通知のターゲットを定義するには、**[!UICONTROL 宛先]**&#x200B;リンク／**[!UICONTROL 追加]**&#x200B;をクリックします。

   ![配信ターゲット母集団のサブスクライバーアプリケーション マッピングと「追加」ボタンを使用したSelect ターゲットダイアログ &#x200B;](assets/push_ios_2.png)

1. 「**[!UICONTROL iOS モバイルアプリケーション (iPhone、iPad) の購読者]**」を選択してモバイルアプリケーションに関連するサービス、アプリケーションの iOS バージョンの順に選択します。

   ![iOS モバイルアプリケーション（iPhone、iPad）のサブスクライバーが選択されたTarget Type ステップ &#x200B;](assets/push_ios_3.png)

1. **[!UICONTROL 一般的な通知（アラート、サウンド、バッジ）]**&#x200B;または&#x200B;**[!UICONTROL サイレント通知]**&#x200B;から&#x200B;**[!UICONTROL 通知タイプ]**&#x200B;を選択します。

   ![通知タイプの「一般」タブ：一般通知（アラート、サウンド、バッジ）またはサイレント通知](assets/push_ios_4.png)

   >[!NOTE]
   >
   >**サイレントプッシュ**&#x200B;モードを使用すると、モバイルアプリケーションに「サイレント」通知を送信できます。 ユーザーは、通知が到着したことを知らされません。 通知は、アプリケーションに直接転送されます。

1. 「**[!UICONTROL タイトル]**」フィールドで、通知センターから使用可能な通知のリストに表示するタイトルのラベルを入力します。

   このフィールドを使用して、iOS 通知ペイロードの **title** パラメーターの値を定義できます。

1. **[!UICONTROL 字幕]**、**字幕**&#x200B;の値、iOS 通知ペイロードのパラメーターを追加することができます。

1. ウィザードの「**[!UICONTROL メッセージコンテンツ]**」セクションにメッセージのコンテンツを入力します。

1. 「**[!UICONTROL サウンドとバッジ]**」タブでは、次のオプションを編集できます。

   * **[!UICONTROL クリーン バッジ]**：このオプションを有効にすると、バッジ値が更新されます。

   * **[!UICONTROL 値]**：新しい未読情報の数をアプリケーションアイコンに直接表示する際に使用する数値を設定します。

   * **[!UICONTROL クリティカルアラートモード]**：このオプションを有効にすると、ユーザーの携帯電話がフォーカスモードに設定されている場合や、iPhoneがミュートされている場合でも、通知にサウンドが追加されます。

   * **[!UICONTROL 名前]**：通知を受信したときにモバイル端末で再生されるサウンドを選択します。

   * **[!UICONTROL 音量]**：サウンドのボリューム（0～100）。

     >[!NOTE]
     > 
     >サウンドは、アプリケーションに組み込まれている必要があり、サービスの作成時に定義される必要があります。
     >

   バッジ値、クリーンバッジ、クリティカルアラートモード、サウンド名の設定を含む![&#x200B; サウンドとバッジのタブ &#x200B;](assets/push_ios_5.png)

1. 「**[!UICONTROL アプリケーション変数]**」タブから、**[!UICONTROL アプリケーション変数]**&#x200B;が自動的に追加されます。 これによって、通知の動作を定義できます。例えば、ユーザーが通知を有効化したときに特定のアプリケーション画面が表示されるように設定できます。

1. 「**[!UICONTROL 詳細]**」タブでは、次の一般的なオプションを編集できます。

   * **[!UICONTROL 可変コンテンツ]**：モバイルアプリケーションがメディアコンテンツをダウンロードできるようにするには、このオプションを有効にします。

   * **[!UICONTROL スレッド ID]**：関連する通知をグループ化するために使用される識別子。

   * **[!UICONTROL カテゴリ]**：アクションボタンを表示するカテゴリ ID の名前。 これらの通知により、ユーザーは、アプリケーションを開いたりアプリケーション内を移動したりせずに、通知に応じて様々なタスクをより迅速に実行できます。

   ![可変コンテンツ、スレッド IDおよびカテゴリフィールドがハイライト表示された詳細タブ &#x200B;](assets/push_ios_6.png)

1. 時間依存通知の場合、次のオプションを指定できます。

   * **[!UICONTROL ターゲットコンテンツ ID]**：通知を開いたときに転送するアプリケーションウィンドウをターゲットにするために使用される識別子。

   * **[!UICONTROL ローンチ画像]**：表示する起動画像ファイルの名前。 ユーザーがアプリケーションの起動を選択した場合、選択した画像がアプリケーションの起動画面ではなく表示されます。

   * **[!UICONTROL 割り込みレベル]**：

     * **[!UICONTROL アクティブ]**：デフォルトでは、通知が直ちに表示され、画面が点灯し、サウンドを再生できます。 通知はフォーカスモードを妨げません。

     * **[!UICONTROL パッシブ]**：画面を点灯させたり、サウンドを再生したりせずに、システムは通知リストに通知を追加します。 通知はフォーカスモードを妨げません。

     * **[!UICONTROL 時間依存]** システムにより通知がすぐに表示され、画面が点灯し、サウンドを再生でき、フォーカスモードで通知することができます。 このレベルでは、Apple からの特別な権限は必要ありません。

     * **[!UICONTROL 重大]** システムにより通知が直ちに表示され、画面が点灯し、ミュートスイッチまたはフォーカスモードがバイパスされます。 このレベルには、Apple からの特別な権限が必要です。

   * **[!UICONTROL 関連性スコア]**：関連性スコアを 0 から 100 に設定します。 通知の概要で通知を並べ替える場合にシステムが使用します。

   ![&#x200B; ターゲットコンテンツ ID、ローンチ画像、中断レベルおよび関連性スコアが入力された詳細タブ &#x200B;](assets/push_ios_7.png)

1. 通知を設定したら、「**[!UICONTROL プレビュー]**」タブをクリックして通知をプレビューします。

   ![電話モックアップにiOS プッシュ通知のタイトルとメッセージを表示する「プレビュー」タブ &#x200B;](assets/push-ios-preview.png)


>[!TAB Android]

Android デバイスで通知を送信するには、次の手順に従います。

1. 「**[!UICONTROL Android 配信（android）]**」配信テンプレートを選択します。

   ![続行](assets/push-template-android.png)をクリックする前に、「Androidで配信」（android）が選択された配信テンプレートリスト

   >[!NOTE]
   > 
   >最新の FCM API（HTTP v1）では、Android プッシュ通知の&#x200B;**配信テンプレート**&#x200B;を更新して、バッチメッセージの数を増やす必要があります。 これを行うには、Android 配信テンプレートのプロパティを参照し、「**配信**」タブで[メッセージのバッチ数量](../../v8/send/configure-and-send.md#delivery-batch-quantity)を **256** に設定します。 この変更を、Android 配信に使用するすべての配信テンプレートと、既存のすべての Android 配信に適用します。


1. 通知のターゲットを定義するには、**[!UICONTROL 宛先]**&#x200B;リンク／**[!UICONTROL 追加]**&#x200B;をクリックします。

   ![Selectのターゲットダイアログ。購読者アプリケーションのマッピングとAndroid配信の「追加」ボタン &#x200B;](assets/push-android-select-target.png)

1. 「**[!UICONTROL Android モバイルアプリケーションの購読者]**」を選択してモバイルアプリケーション（この場合は Neotrips）に関連するサービスを選択し、アプリケーションの Android バージョンを選択します。

   ![Android モバイルアプリケーションのサブスクライバーが選択されたTarget Type ステップ &#x200B;](assets/push-android-subscribers.png)

1. 次に通知の内容を入力します。

   ![&#x200B; メッセージの種類オプション、メッセージテキストおよびアプリケーション変数テーブルを含む「Android配信コンテンツ」タブ &#x200B;](assets/push-android-content.png)

1. 「**[!UICONTROL 顔文字を挿入]**」アイコンをクリックして、プッシュ通知に顔文字を挿入します。

1. 「**[!UICONTROL アプリケーション変数]**」フィールドで、それぞれの変数の値を入力します。 例えば、ユーザーが通知を有効化したときに表示される特定のアプリケーション画面を設定できます。

1. 通知を設定したら、「**[!UICONTROL プレビュー]**」タブをクリックして通知をプレビューします。

   <!--![](assets/push-android-preview.png)-->

>[!ENDTABS]


## プッシュ通知のテスト、送信、監視 {#push-test}

配達確認や最終配信を送信するには、他の配信と同じプロセスを使用します。

配信を検証する方法については、[電子メールをプレビューしてテストする](preview-and-proof.md)を参照してください。

[&#x200B; メールの送信と監視](send.md)で配信を確認および送信する方法について説明します

メッセージを送信した後は、配信を監視およびトラッキングできます。 プッシュ通知の配信失敗の理由について詳しくは、[&#x200B; プッシュ通知のエラータイプ &#x200B;](delivery-failures.md#push-error-types)を参照してください。

