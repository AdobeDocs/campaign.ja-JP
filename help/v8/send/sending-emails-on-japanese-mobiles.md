---
product: campaign
title: Adobe Campaign と日本の携帯電話にメールを送る
description: 日本の携帯電話で読むメールを設定、デザイン、送信する方法を学ぶ
feature: Email, Email Design
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 02cca21f-b1ac-4ac2-9761-015f6c7f5567
TQID: 'https://experienceleague.adobe.com/LexEFgpaidGnonpgRFTasSk7Jr3Nc7443R8kj0kOLlM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '930'
ht-degree: 77%
---
# 日本の携帯電話向けのメールの送信 {#sending-emails-on-japanese-mobiles}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、受信者が正しく受信するメッセージを配信できるように、日本のモバイル メール形式を選択し、サイズと画像の制限に従い、デコ メールの診断、タイポロジルール、プルーフを使用してテストする方法について説明します。

>[!ENDSHADEBOX]

## 日本の携帯電話向けのメールフォーマット {#email-formats-for-japanese-mobiles}

Adobe Campaign は、日本の携帯電話向けに特化したメールフォーマットとして、**デコメール**（DoCoMo 携帯）、**デコレメール**（Softbank 携帯）および&#x200B;**デコレーションメール**（KDDI au 携帯）の 3 種を用意しています。 これらのフォーマットには、コーディング、構造、サイズに関する特定の制約事項があります。 制限と推奨事項について詳しくは、[制限と推奨事項](#limitations-and-recommendations)を参照してください。

これらのフォーマットのいずれかでメッセージが正しく受信されるようにするには、対応するプロファイルで「**[!UICONTROL デコメール（DoCoMo）]**」、「**[!UICONTROL デコレメール（Softbank）]**」または「**[!UICONTROL デコレーションメール（KDDI au）]**」を選択することをお勧めします。

![受信者の一般タブ。電子メール形式リストが開いている状態：Unknown、Text、HTML、Deco-mail、Decore Mail、Decore Mail](assets/deco-mail_03.png)

ただし、「**[!UICONTROL メールフォーマット]**」オプションを「**[!UICONTROL 不明]**」、「**[!UICONTROL HTML]**」または「**[!UICONTROL テキスト]**」のままにした場合は、メール送信時に、メッセージが正しく表示されるように日本独自のフォーマットが自動検出されます。

この自動検出システムは、**[!UICONTROL メールフォーマットの管理]**&#x200B;メールルールセットに定義されているドメインのリストに基づいています。 メール形式の管理について詳しくは、[Campaign Classic ドキュメント](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/additional-configurations/email-deliverability.html?lang=ja#managing-email-formats)を参照してください。

## 制限事項とレコメンデーション {#limitations-and-recommendations}

日本のプロバイダー（Softbank、DoCoMo、KDDI au）が取り扱う携帯電話で読まれるメールの送信に関しては、いくつかの制約事項があります。

これらの事項を必ず満たすようにしてください。

* 画像は JPEG 形式または GIF 形式の画像のみにしてください。
* 厳密に 10,000 バイト未満のテキストセクションと HTML セクションから成る配信を作成します（KDDI au および DoCoMo 向け）。
* 画像の合計サイズ（エンコード前）が 100 KB 未満になるようにします。
* 1 件のメッセージにつき 20 件を超える画像を使用しないようにしてください。
* 縮小サイズの HTML フォーマットを使用します（各オペレーターで使用できるタグの数は制限されています）。

>[!NOTE]
>
>メッセージを作成する際には、各オペレーター固有の制限事項を考慮する必要があります。 製品ドキュメントを参照してください。


## メールコンテンツのテスト {#testing-the-email-content}

### メッセージのプレビュー {#previewing-the-message}

Adobe Campaign では、メッセージのフォーマットが日本の携帯電話への送信に適合しているかどうかを確認できます。

コンテンツを定義してメールの件名を入力したら、メッセージを作成する際に表示と書式設定を確認できます。

コンテンツ編集ウィンドウの「**[!UICONTROL プレビュー]**」タブで&#x200B;**[!UICONTROL 詳細...／デコメールの診断]**&#x200B;をクリックすると、次のことができます。

* HTML コンテンツのタグが日本独自のフォーマットの制約を満たしていることのチェック
* メッセージに含まれる画像の数がフォーマットの制限を超えていないことのチェック（20 以下）
* メッセージの合計サイズのチェック（100 KB 未満）

  ![&#x200B; サポートされていないタグと100 kBのサイズ制限に関する警告を一覧表示するDeco-mail診断タブを含む結果ウィンドウのプレビュー](assets/deco-mail_06.png)

### タイポロジルールを実行 {#running-typology-rule}

プレビュー診断に加えて、配達確認または配信を送信する際に 2 番目のチェックが実行されます。特殊なタイポロジルール「**[!UICONTROL デコメールの検証]**」が分析中に開始されます。

>[!IMPORTANT]
>
>このタイポロジルールは、1 人以上の受信者が&#x200B;**[!UICONTROL デコメール（DoCoMo）]**、**[!UICONTROL デコレメール（Softbank）]**&#x200B;または&#x200B;**[!UICONTROL デコレーションメール（KDDI au）]**&#x200B;フォーマットでメールを受信するように設定されている場合にのみ実行されます。

このタイポロジルールでは、特にメールの合計サイズ、HTML セクションとテキストセクションのサイズ、メッセージ内の画像の数、HTML コンテンツのタグなどに関して、配信が日本のオペレーターによって定義された[フォーマットの制約](#limitations-and-recommendations)を守っていることを確認します。

### 配達確認の送信 {#sending-proofs}

配達確認を送信して配信をテストできます。 配達確認を送信する際、代用アドレスを使用している場合は、使用しているプロファイルのメールフォーマットに対応しているアドレスを入力してください。

例えば、プロファイルのメールフォーマットが&#x200B;**[!UICONTROL デコレメール（Softbank）]**&#x200B;で事前に定義されている場合は、プロファイルのアドレスを test@softbank.ne.jp に置換してください。

![softbank.ne.jp テスト アドレスをプロファイルにマッピングしたアドレス モードの置き換えに、プルーフ ダイアログを送信する](assets/deco-mail_05.png)

## メッセージの送信 {#sending-messages}

Campaign を使用して日本語メールフォーマットでメールを受信者に送信するには、2 つのオプションがあります。

* 2つの配信を作成します。1つは日本語の受信者に対してのみ、もう1つは他の受信者に対してです。[日本語の形式に対して特定の配信をデザインする](#designing-a-specific-delivery-for-japanese-formats)を参照してください。
* 1つの配信を作成すると、Adobe Campaignが使用する形式を自動的に検出します。[すべての形式の配信をデザイン &#x200B;](#designing-a-delivery-for-all-formats)します。

### 日本独自のフォーマットに対応する配信のデザイン {#designing-a-specific-delivery-for-japanese-formats}

日本の携帯電話向けと、標準のメールフォーマットを使用する受信者向けの 2 つの配信を含むワークフローを作成できます。

これを実行するには、ワークフローで&#x200B;**[!UICONTROL 分割]**&#x200B;アクティビティを使用し、フィルター条件として日本独自のメールフォーマット（デコメール、デコレーションメール、デコレメール）を定義します。

![3つのメール形式の条件をOrで組み合わせたフィルターダイアログ：Deco-mail、Decore Mail、Decore Mail](assets/deco-mail_08.png)

![&#x200B; ワークフロー：クエリ、重複排除、メール形式による日本語のモバイル配信および標準配信への分割](assets/deco-mail_07.png)

### すべてのフォーマットに対応する配信のデザイン {#designing-a-delivery-for-all-formats}

Adobe Campaign がドメインに応じてフォーマットを動的に管理する場合（プロファイルのメールフォーマットを「**[!UICONTROL 不明]**」、「**[!UICONTROL HTML]**」または「**[!UICONTROL テキスト]**」とした場合）は、すべての受信者に同じ配信を送信できます。

標準受信者と同様に、日本のモバイル上のユーザーに対してもメッセージコンテンツが正しく表示されます。

>[!IMPORTANT]
>
>日本独自のメールフォーマット（デコメール、デコレーションメール、デコレメール）に関連する特別な機能については注意が必要です。 制限について詳しくは、[制限と推奨事項](#limitations-and-recommendations)を参照してください。
