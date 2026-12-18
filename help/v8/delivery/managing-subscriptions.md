---
product: campaign
title: 購読を管理
description: Adobe Campaign での購読の管理方法を説明します。
feature: Subscriptions
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 16dddd4a-2e1a-4c78-8168-f656657bb9b8
TQID: 'https://experienceleague.adobe.com/BrXFZAa9EiCWFYN6DabgLk9pjw3rS5TXCgzV63e5xmE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
  - id: d4adbfcb-4ec0-5691-b003-d940294aa34c
    internal-label: Subscriptions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1287'
ht-degree: 93%
---
# 購読を管理{#managing-subscriptions}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;情報サービスの作成、購読者の追加と削除、購読者への配信、購読および購読解除メカニズムの設定を行って、プロセスと購読者の管理を自動化する方法について説明します。

>[!ENDSHADEBOX]

## 情報サービスについて {#about-information-services}

情報サービスは、次のもので構成されます。

* 登録および購読（オプトイン）
* 登録解除、自発的購読解除（オプトアウト）または自動購読解除（試用オファーなどの期間限定サービス）
* 購読および購読解除の確認の仕組み（確認を使用する単純な仕組みやダブルオプトインなど）
* 購読者履歴のトラッキング

標準機能として、これらのサービスには、サブスクライバートラッキング、ロイヤルティレベル、サブスクリプション解除のトレンドなど、固有の統計レポートが含まれます。

メールの場合、必須の購読解除リンクが自動的に生成されて、オプトイン／オプトアウトプロセス全体が完全に自動化され、履歴をトラッキングすることで、実施基準に対する完全遵守を保証できます。

次の 3 つのサービス購読／購読解除モードがあります。

1. 手動
1. インポート（購読のみ）
1. Web フォーム

>[!NOTE]
>
>ダブルオプトインを備えた購読フォームを作成するサンプルについて詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-forms/use-cases-web-forms#create-a-subscription--form-with-double-opt-in){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

## 情報サービスの作成 {#creating-an-information-service}

関連する確認メッセージや購読者への自動配信を備えた情報サービスを作成し、そのサービスの購読を管理できます。

情報サービスマップにアクセスするには、「**[!UICONTROL プロファイルとターゲット]**」タブを開いて、「 **[!UICONTROL サービスと購読]**」リンクをクリックします。

![](assets/s_ncs_user_services_new.png)

既存のサービスを編集するには、サービス名をクリックします。 サービスを作成するには、リストの上にある「**[!UICONTROL 作成]**」ボタンをクリックします。

![](assets/s_ncs_user_services_add.png)

* 「**[!UICONTROL ラベル]**」フィールドにサービスの名前を入力し、配信チャネル（メール、モバイル、X （旧Twitter）、モバイルアプリケーション）を選択します。

  >[!NOTE]
  >
  >X サブスクリプションについて詳しくは、[この節](../send/twitter.md)を参照してください。 モバイルアプリケーションのサブスクリプションについて詳しくは、[&#x200B; プッシュ通知について](../send/push.md)を参照してください。

* メールタイプのサービスの場合は、「**配信モード**」を選択します。 選択できるモードは、「**[!UICONTROL ニュースレター]**」または「**[!UICONTROL バイラル]**」です。
* 購読または購読解除の&#x200B;**確認メッセージ**&#x200B;を送信できます。 そのためには、対応する配信の作成に使用する配信テンプレートを「**[!UICONTROL 購読]**」フィールドおよび「**[!UICONTROL 購読解除]**」フィールドから選択します。 このテンプレートは、定義済みのターゲットではなく、「**[!UICONTROL 購読]**」タイプのターゲットマッピングを使用して設定されている必要があります。 セクション [電子メール チャネルについて](../send/email.md)を参照してください。
* デフォルトでは、購読は無制限です。 「**[!UICONTROL 無制限]**」オプションを選択解除して、サービスの有効期間を定義できます。 期間は日数（「**[!UICONTROL 日]**」）または月数（「**[!UICONTROL 月]**」）で指定できます。

サービスを保存すると、サービスと購読リストに追加されます。編集するにはサービス名をクリックします。 複数のタブが表示されます。 「**[!UICONTROL 購読]**」タブには、情報サービスの購読者のリスト（「**[!UICONTROL アクティブな購読]**」タブ）または購読／購読解除履歴（「**[!UICONTROL 履歴]**」タブ）を表示できます。 また、このタブから購読者を追加および削除できます。 [購読者の追加と削除](#adding-and-deleting-subscribers)を参照してください。

![](assets/s_ncs_user_services_subscriptions.png)

「**[!UICONTROL 詳細...]**」ボタンを使用して、選択した受信者の購読プロパティを表示できます。

受信者の購読プロパティは変更できます。

![](assets/s_ncs_user_services_modify.png)

ダッシュボードで「**[!UICONTROL レポート]**」タブをクリックして、購読レベルの変更、合計購読者数などの購読をトラッキングします。レポートをアーカイブして、このタブに履歴を表示できます。

## 購読者の追加と削除 {#adding-and-deleting-subscribers}

購読者を追加するには、情報サービスの「**[!UICONTROL 購読]**」タブから、「**[!UICONTROL 追加]**」をクリックします。 購読者のリストを右クリックして、「**[!UICONTROL 追加]**」を選択することもできます。 購読するプロファイルを保存するフォルダーを選択し、購読するプロファイルを選択し、「**[!UICONTROL OK]**」をクリックして確定します。

購読者を削除するには、購読者を選択して「**[!UICONTROL 削除]**」をクリックします。 購読者のリストを右クリックして、「**[!UICONTROL 削除]**」を選択することもできます。

どちらの場合も、購読解除用の配信テンプレートがサービスに添付されていれば、該当するユーザーに確認メッセージを送信できます（[情報サービスの作成](#creating-an-information-service)を参照）。 確認メッセージで、この配信を確定することも、しないこともできます。

![](assets/s_ncs_user_services_update.png)

[購読と購読解除の仕組み](#subscription-and-unsubscription-mechanisms)を参照してください。

## サービスの購読者への配信 {#delivering-to-the-subscribers-of-a-service}

情報サービスの購読者に配信するために、次の例のように、関連する情報サービスの購読者をターゲットにできます。

![](assets/s_ncs_user_wizard_target_is_a_service01.png)

>[!CAUTION]
>
>ターゲットマッピングは「**[!UICONTROL 購読]**」にする必要があります。

「**[!UICONTROL 情報サービスの購読者]**」を選択し、「**[!UICONTROL 次へ]**」をクリックします。

![](assets/s_ncs_user_wizard_target_is_a_service02.png)

ターゲットとする情報サービスを選択し、「**[!UICONTROL 完了]**」をクリックします。

![](assets/s_ncs_user_wizard_target_is_a_service03.png)

「**[!UICONTROL プレビュー]**」タブに、選択した情報サービスの購読者のリストが表示されます。

## 購読と購読解除の仕組み {#subscription-and-unsubscription-mechanisms}

購読および購読解除の仕組みを設定して、プロセスと購読者管理を自動化できます。

>[!NOTE]
>
>新しい購読者に確認メッセージを送信できます。\
>このメッセージの内容は、情報サービスの設定で、「**[!UICONTROL 購読]**」フィールドまたは「**[!UICONTROL 購読解除]**」フィールドから定義できます。
>
>確認メッセージは、このフィールドで指定した配信テンプレートから作成されます。 このターゲットマッピングは「**[!UICONTROL 購読]**」にする必要があります。

![](assets/s_ncs_user_subscribe_confirmation.png)

### 受信者のサービスへの購読登録 {#subscribing-a-recipient-to-a-service}

次の方法で、受信者を情報サービスに登録できます。

* サービスを手動で追加するには、受信者のプロファイルの「**[!UICONTROL 購読]**」タブから「**[!UICONTROL 追加]**」をクリックし、該当する情報サービスを選択します。

* 一連の受信者をこのサービスに自動的に購読登録します。 受信者のリストは、フィルタリング操作、グループ、フォルダー、インポートまたはマウスを使用した直接選択から取得できます。 この受信者を購読登録するには、プロファイルを選択して右クリックします。 **[!UICONTROL アクション／サービスの購読選択]**&#x200B;を選択し、該当するサービスを選択して、操作を開始します。
* 受信者をインポートして、情報サービスに自動的に購読登録します。 そのためには、インポートアシスタントの最後のステップで、該当するサービスを選択します。

  詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/import){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

* 受信者をサービスに購読登録できる ｗeb フォームを使用します。

  詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-applications/about-web-applications){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

* ターゲティングワークフローを作成し、「**[!UICONTROL 購読サービス]**」ボックスを使用します。

  ![](assets/s_ncs_user_subscribe_from_wf.png)

  ワークフローとその使用方法について詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/automation/workflows/introduction/about-workflows){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

### 受信者のサービスからの購読解除 {#unsubscribing-a-recipient-from-a-service}

#### 手動での購読解除 {#manual-unsubscribing}

法令により、メール配信には購読解除リンクを含める必要があります。 受信者は、このリンクをクリックして自分のプロファイルを更新し、今後の配信のターゲットから除外させることができます。

デフォルトの登録解除リンクは、配信アシスタントに表示されるコンテンツエディターのツールバーにある最後のボタンから挿入されます（[パーソナライゼーションについて](../send/personalize.md)を参照）。 受信者がこのリンクをクリックすると、プロファイルがブロックリストに登録されます（オプトアウト）。つまり、この受信者は、あらゆる配信アクションのターゲットにされなくなります。

ただし、受信者は、すべてのサービスを購読解除することなく、1 つのサービスの登録解除を選択できます。 この選択を可能にするには、web フォームを使用するか（[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/web-forms/adding-fields-to-a-web-form#subscription-checkboxes){target="_blank"}（Campaign v8 ドキュメント）を参照）、パーソナライズされた購読解除リンクを挿入します。 詳しくは、[Campaign v8 ドキュメント](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/personalize/personalization-blocks.html?lang=ja){target="_blank"}を参照してください。

受信者プロファイルから手動で受信者を購読解除することもできます。 そのためには、該当する受信者の「**[!UICONTROL 購読]**」タブをクリックし、該当する情報サービスを選択し、「**[!UICONTROL 削除]**」をクリックします。

また、該当する情報サービスから、1 人以上の受信者を購読解除できます。 そのためには、その情報サービスの「**[!UICONTROL 購読]**」タブをクリックし、該当する受信者を選択し、「**[!UICONTROL 削除]**」をクリックします。

#### 自動での購読解除 {#automatic-unsubscription}

情報サービスの期間を限定することができます。 有効期間が期限切れになると、受信者は自動的に購読解除されます。 この期間は、サービスプロパティの「**[!UICONTROL 編集]**」タブで指定します。 期間は日数で表します。

![](assets/s_ncs_user_services_delay.png)

母集団の購読解除ワークフローを設定することもできます。 そのためには、購読ワークフローと同じ手順に従いますが、「**[!UICONTROL 購読解除]**」オプションを選択します。 [受信者のサービスへの購読登録](#subscribing-a-recipient-to-a-service)を参照してください。

### 購読者のトラッキング {#subscriber-tracking}

ダッシュボードの「**[!UICONTROL レポート]**」リンクを使用して、情報サービスの購読の変化をトラッキングできます。

![](assets/s_ncs_user_services_report.png)
