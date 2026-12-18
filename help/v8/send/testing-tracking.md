---
title: メッセージトラッキングのテスト
description: 配信を送信する前にメッセージトラッキングをテストする方法について説明します
feature: Monitoring
role: User
level: Beginner
exl-id: 16ad36b7-c13e-4b77-86ca-41c9ef174172
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/sCrSBuIMzs-KanEWOMDXuWTHjSnwNtkJe-PxOcumIBE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a39dbcf0-89cb-4765-9bcb-cf9dfbe2875f
    internal-label: Troubleshooting
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '765'
ht-degree: 6%
---
# メッセージトラッキングのテスト {#testing-tracking}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、テスト配信の作成と送信方法、トラッキングワークフローとログの確認方法、および受信者のトラッキングタブを確認して、キャンペーンが公開される前にトラッキングの問題を特定して修正する方法を説明します。

>[!ENDSHADEBOX]

配信をオーディエンス全体に送信する前に、トラッキング機能をテストして、すべてのリンクが正しく動作し、トラッキングデータが適切に取得されていることを確認することが重要です。 この検証プロセスは、キャンペーンが公開される前にトラッキングの問題を特定して修正し、リンクリダイレクト、トラッキングピクセルの読み込み、データ収集に関する潜在的な問題を防ぐのに役立ちます。

テスト追跡を使用すると、次のことが可能になります。

* メッセージ内のすべてのリンクが正しく追跡され、適切にリダイレクトされていることを確認します
* ミラーページリンクが機能し、追跡されていることを確認します
* 開いたトラッキングでトラッキングピクセルが正しく読み込まれることを確認します
* URL内のパーソナライズされたパラメーターが正確にキャプチャされていることを確認します
* トラッキングテクニカルワークフローがデータを正しく処理することを検証する

ミラーページ、メールログ、リンクのトラッキングをテストするには、次の手順に従います。

## 手順1：テスト配信の作成 {#create-test-delivery}

1. テストに使用する新しいメール配信を作成します。 [詳しくは、配信の作成方法を参照してください](../start/create-message.md)
1. 追跡したいリンクを含むメールコンテンツをデザインします。 [電子メールコンテンツデザインの詳細](defining-the-email-content.md)
1. メールコンテンツにミラーページのパーソナライゼーションブロックを追加します。 [&#x200B; パーソナライゼーションブロックについて詳しく見る](personalization-blocks.md)

   メールコンテンツエディターで「含める」と「ミラーページへのリンク」を選択した![Personalization メニュー](assets/mirror-page-insert.png)

1. メールを受信するユーザーを指定します。 このユーザーは電子メールを開き、含まれるリンクをクリックする必要があるので、必ず制御するテスト受信者アドレスを選択してください。 [&#x200B; テストプロファイルについて学ぶ](../audiences/test-profiles.md)

## 手順2：テスト配信の送信 {#send-test}

1. 配信設定でトラッキングが有効になっていることを確認します。
   * 配信の&#x200B;**[!UICONTROL プロパティ]**&#x200B;を開きます
   * 「**[!UICONTROL トラッキングと画像]**」セクションに移動
   * 「**[!UICONTROL トラッキングをアクティブ化]**」がオンになっていることを確認します
   * 開封数を追跡する場合は、**[!UICONTROL 開封数の追跡]**&#x200B;がオンになっていることを確認してください

   「トラッキングを有効にし、トラッキングを開く」がチェックされ、トラッキングされたURL リストが表示された![&#x200B; トラッキングと画像ダイアログ &#x200B;](assets/s_ncs_user_email_del_tracking_param.png)

   [URL トラッキングオプションについて詳しく見る](url-tracking.md)

1. テスト受信者に配信を送信します。 [配信の送信に関する詳細情報](configure-and-send.md)

## 手順3：トラッキング機能の確認 {#verify-tracking}

1. メールを受信したら、それを開いてミラーページのリンクをクリックします。 [&#x200B; ミラーページについて学習](mirror-page.md)
1. メール内の様々なリンクをクリックして、トラッキングデータを生成します。
1. ミラーページに正しくリダイレクトされたら、**[!UICONTROL 管理/実稼動/テクニカルワークフロー]** フォルダーにアクセスします。 [&#x200B; ワークフローについて学ぶ](../config/workflows.md)
1. **[!UICONTROL トラッキング]** ワークフローを開きます。
1. ワークフローを開始するか、**[!UICONTROL スケジューラー]** アクティビティを右クリックし、**[!UICONTROL 保留中のタスクを今すぐ実行]**&#x200B;を選択します。
1. ワークフローがトラッキングログを処理するのに約30秒待ちます。
1. ワークフローの「**[!UICONTROL 監査]**」タブをSelectします。 トラッキングログレコードが少なくとも1つ見つかっていることを確認します。 新しいログが表示されていない場合は、「**[!UICONTROL 更新]**」をクリックします。

1. 配信のトラッキングログを確認します。
   * 配信に戻ります
   * 「**[!UICONTROL トラッキング]**」タブをSelectします
   * クリックしたURLやその他のトラッキングイベントと共にトラッキングログのリストが表示されることを確認します

   ラベル、クリックして開くタイプ、受信者を示すトラッキングログのリストが表示された![配信トラッキングタブ &#x200B;](assets/s_ncs_user_delivery_tracking_tab.png)

## 手順4:「受信者の追跡」タブを確認する {#check-recipient-tracking}

1. テストに使用した受信者のプロファイルページに移動します。 [&#x200B; プロファイルの表示について](../audiences/view-profiles.md)
   * 受信者のプロファイルページは、デフォルトでは、**[!UICONTROL プロファイルとターゲット／受信者]**&#x200B;フォルダーにあります。

1. 「**[!UICONTROL トラッキング]**」タブをSelectします。 [&#x200B; トラッキングログの詳細](tracking-logs.md)

   ![日付、ラベル、種類、配信を含むトラッキングログを一覧表示する受信者プロファイルの「トラッキング」タブ &#x200B;](assets/s_ncs_user_select_tracking_tab_from_recipient.png)

1. トラッキングレコードが次のように表示されることを確認します。
   * **[!UICONTROL Type]**&#x200B;列の&#x200B;**[!UICONTROL ミラーページ]**&#x200B;の値
   * メール開封用の&#x200B;**[!UICONTROL Type]**&#x200B;列の&#x200B;**[!UICONTROL Open]**&#x200B;値
   * **[!UICONTROL 電子メールのクリック数]**&#x200B;値（**[!UICONTROL Type]**&#x200B;列）（リンククリック数）

## トラブルシューティングテスト {#troubleshooting-tracking-test}

トラッキングログが表示されない場合：

1. **配信設定を確認**：配信に移動し、**[!UICONTROL プロパティ]**&#x200B;にアクセスして、**[!UICONTROL トラッキングを有効にする]**&#x200B;と&#x200B;**[!UICONTROL トラッキングを開く]**&#x200B;の両方のオプションがオンになっていることを確認します。 [URL トラッキングオプションの詳細](url-tracking.md)

1. **トラッキングワークフローを確認**: **[!UICONTROL トラッキング]** テクニカルワークフローがエラーなく実行されていることを確認します。 [&#x200B; トラッキングワークフローのトラブルシューティングについて説明します](tracking-logs.md#check-tracking-workflow)

1. **URL形式を確認**:URLが正しくフォーマットされ、区切り文字で囲まれていることを確認します。 [&#x200B; トラッキング対象リンクの設定について詳しく見る](tracked-links.md)

1. **電子メールクライアントの動作を確認**：一部の電子メールクライアントでは、トラッキングピクセルがブロックされたり、リンクが変更されたりする場合があります。 別のメールクライアントでテストしてみます。 [配信のベストプラクティスについて学ぶ](../start/delivery-best-practices.md)

1. **処理を待ちます**: トラッキング ワークフローはデフォルトで毎時間実行されます。 手動でトリガーする場合は、結果を確認する前に処理に十分な時間を確保してください。 [&#x200B; トラッキングログの詳細](tracking-logs.md)

## 関連トピック {#related-topics}

* [トラッキング対象リンクを設定する方法を学ぶ](tracked-links.md)
* [トラッキングログへのアクセス方法を説明します](tracking-logs.md)
* [トラッキングレポートについて](../reporting/delivery-reports.md#tracking-indicators)

