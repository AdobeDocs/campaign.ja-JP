---
product: campaign
title: 配信テンプレートを操作
description: Campaign で配信テンプレートを作成および使用する方法を学ぶ
feature: Email, Push, SMS, Direct Mail, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3a4de36e-ba24-49ec-8113-f32f12c8ecdd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/bgnDExQAdWAsulXRjLGA46VthqPYWfNZRJ66C4ppF9M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1225'
ht-degree: 85%
---
# 配信テンプレートの操作 {#work-with-delivery-template}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;組み込みテンプレートの複製、配信の変換、テンプレートの作成、テンプレートを使用して、設定を再利用して実装を容易にし、標準化する方法を説明します。

>[!ENDSHADEBOX]

## 配信テンプレートの基本を学ぶ

各配信は、テンプレートに基づいて作成されます。 テンプレートは、実装を容易にし、標準化するのに再利用できる設定です。 ビルトインのテンプレートまたはカスタムテンプレートを使用できます。

テンプレートには、次のような部分的または完全な設定を含めることができます。

* [タイポロジルール](../../automation/campaign-opt/campaign-typologies.md)
* 送信者と返信先のアドレス
* 基本的な[パーソナライゼーションブロック](../send/personalization-blocks.md)
* [ミラーページ](../send/mirror-page.md)へのリンクと購読解除リンク
* コンテンツ、会社のロゴまたは署名
* リソースの有効性、再試行パラメーター、強制隔離設定など、その他の配信プロパティ。

![&#x200B; ビデオリンクの再生アイコン &#x200B;](assets/do-not-localize/how-to-video.png) [&#x200B; ビデオでこの機能を見つける](#delivery-template-video)

配信テンプレートは、エクスプローラーの&#x200B;**[!UICONTROL リソース／テンプレート／配信テンプレート]**&#x200B;フォルダーに保存されます。 Adobe Campaign では、次の 2 つのタイプのテンプレートを使用できます。

1. Adobe Campaign **ビルトインの**&#x200B;配信テンプレート - ビルトインのテンプレートは各チャネルで使用できます。 変更または削除しないでください。 各配信チャネルの基本設定が含まれています。 管理者は、デフォルト値を設定するか、トラッキングパラメーターや送信者のメールアドレスの変更など、特定の機能をエンドユーザーに制限できます。 ビルトインのテンプレートは、テンプレートのリストに太字で表示されます。

1. **カスタム**&#x200B;配信テンプレート - Adobe Campaign 管理者は、新しい配信テンプレートを作成できます。 ベストプラクティスは、テンプレートをゼロから作成するのではなく、組み込みテンプレートを複製して更新することです。 例えば、メール配信テンプレートを設定すると、ユーザーはこのテンプレートから配信を作成する際に、テキストまたは HTML コンテンツを入力するだけで済みます。 他のすべての設定は、既に定義されています。

>[!NOTE]
>
>使用できるテンプレートの種類は、ユーザー自身が持つアクセス権、ユーザーのインスタンス設定およびコンテキストによって異なります。 例えば、情報サービスを作成する際に、確認メッセージ用の配信テンプレートをリンクするとします。その場合にアクセスできるテンプレートは、ターゲットマッピングが購読マッピングであるテンプレートのみです。 このコンテキストでは、他のテンプレートは表示されません。 詳しくは、[&#x200B; ターゲットマッピングの操作](../audiences/target-mappings.md)および[&#x200B; サブスクリプションとサブスクリプション解除の管理](../start/subscriptions.md)を参照してください。


## テンプレートの作成 {#create-a-delivery-template}

配信テンプレートを作成するには、組み込みテンプレートを複製するか、既存の配信をテンプレートに変換します。 また、配信テンプレートをゼロから作成することもできますが、これはお勧めしません。 これらの方法について詳しくは、以下で詳しく説明します。

### 既存のテンプレートの複製{#copy-an-existing-template}

Campaign には、各チャネル用の一連のビルトインのテンプレート（メール、プッシュ、SMS、ダイレクトメールなど）が付属しています。

配信テンプレートを作成する最も簡単な方法は、組み込みテンプレートを複製してカスタマイズすることです。

配信テンプレートを複製するには、次の手順に従います。

1. Adobe Campaign エクスプローラーで、**[!UICONTROL リソース／テンプレート／配信テンプレート]**&#x200B;を参照します。
1. ビルトインの配信テンプレートを選択します。 ビルトインのテンプレートはリスト内で太字で表示されています。
1. 右クリックして、「**[!UICONTROL 複製]**」を選択します。

   右クリックメニューを開き、組み込みテンプレートで「複製」を選択した![配信テンプレートリスト &#x200B;](assets/duplicate-built-in-template.png)

1. テンプレート設定を定義し、新しいテンプレートを保存します。

   ![&#x200B; ラベル、送信元アドレス、件名、HTML コンテンツを含む重複した電子メールテンプレートのプロパティ &#x200B;](assets/delivery-template-new.png)

このテンプレートが配信テンプレートのリストに追加されます。 これで、新しい配信を作成する際にテンプレートを選択できます。

![配信テンプレートのドロップダウンリストには、ビルトインテンプレートと新しいカスタムテンプレートのお知らせメール配信](assets/select-the-new-template.png)が表示されます

### 既存の配信をテンプレートに変換する {#convert-an-existing-delivery}

配信をテンプレートに変換すると、新しい繰り返し配信アクションの作成に使用できます。

配信をテンプレートに変換するには、次の手順に従います。

1. 配信リストから配信を選択します。配信リストには、Campaign エクスプローラーの&#x200B;**[!UICONTROL キャンペーン管理]**&#x200B;ノードからアクセスできます。

1. 右クリックして&#x200B;**[!UICONTROL アクション／テンプレートとして保存]**&#x200B;を選択します。

   ![操作とテンプレートとして保存を選択した配信リストの右クリックメニュー](assets/save-as-template.png)

1. 配信プロパティを編集し、（「**[!UICONTROL フォルダー]**」フィールドに）新しいテンプレートを保存する必要があるフォルダーと、（「**[!UICONTROL 実行フォルダー]**」フィールドに）このテンプレートに基づいて作成された配信を作成する必要があるフォルダーを選択します。

   ![新しいテンプレートの実行フォルダー、フォルダー、ルーティング フィールドを含む配信プロパティ &#x200B;](assets/template-select-folders.png)

### 新しいテンプレートの作成 {#create-a-new-template}

>[!NOTE]
>
>設定エラーを防ぐために、新しいテンプレートを作成するのではなく、[組み込みテンプレートを複製](#copy-an-existing-template)してプロパティをカスタマイズすることをお勧めします。

配信テンプレートを最初から設定するには、次の手順に従います。

1. Campaign エクスプローラーで&#x200B;**リソース**&#x200B;フォルダーを選択し、**テンプレート**／**配信テンプレート**&#x200B;を選択します。
1. ツールバーで「**新規**」をクリックして、新しい配信テンプレートを作成します。
1. フォルダーの&#x200B;**ラベル**&#x200B;と&#x200B;**内部名**&#x200B;を設定します。
1. テンプレートを保存してから再度開きます。
1. 「**プロパティ**」ボタンで、設定を調整します。
1. 「**一般**」タブで、**実行フォルダー**、**フォルダー**、**ルーティング**&#x200B;の各ドロップダウンメニューで選択された場所を確定または変更します。
1. 「**メールパラメーター**」カテゴリにメールの件名とターゲット母集団を入力します。
1. **HTML コンテンツ**&#x200B;を追加してテンプレートをパーソナライズします。[ミラーページのリンク](../send/mirror-page.md)と購読解除リンクを表示することもできます。
1. 「**プレビュー**」タブを選択します。 **パーソナライゼーションをテスト**&#x200B;ドロップダウンメニューで&#x200B;**受信者**&#x200B;を選択し、選択したプロファイルとしてテンプレートをプレビューします。
1. 「**保存**」をクリックします。 これで、テンプレートを配信で使用できるようになります。


## テンプレートの使用 {#use-a-delivery-template}

### テンプレートからの配信の作成 {#create-a-delivery-from-a-template}

既存のテンプレートをベースにして配信を作成するには、利用可能な配信テンプレートのリストからテンプレートを選択します。

![配信テンプレートのドロップダウンリストには、ビルトインテンプレートと新しいカスタムテンプレートのお知らせメール配信](assets/select-the-new-template.png)が表示されます

テンプレートが表示されない場合は、フィールドの右にある&#x200B;**[!UICONTROL リンクを選択]**&#x200B;フォルダーをクリックし、Campaign フォルダーを参照します。

配信テンプレートを表示する![&#x200B; フォルダー選択ダイアログ。配信テンプレートフィールドから開きます](assets/browse-templates.png)

目的のディレクトリを「**[!UICONTROL フォルダー]**」フィールドから選択するか、**[!UICONTROL サブレベルを表示]**&#x200B;アイコンをクリックして現在のディレクトリのサブツリーに含まれるディレクトリのコンテンツを表示します。

使用する配信テンプレートを選択し、「**[!UICONTROL OK]**」をクリックします。

### テンプレートの実行 {#execute-a-template}

最初に配信を作成することなく、テンプレートリストから直接テンプレートの実行を開始できます。 配信テンプレートは、以下に説明するように手動で実行することも、[この節](https://experienceleague.adobe.com/ja/docs/campaign/automation/workflows/wf-activities/action-activities/delivery)で説明するようにイベントによってトリガー（サーバーにファイルが存在する場合など、設定された時刻に実行）することもできます。

テンプレートを手動で実行するには、次の手順に従います。

1. 実行するテンプレートを選択し、右クリックします。 **[!UICONTROL アクション／配信テンプレートを実行]**&#x200B;を選択します。

   また、**[!UICONTROL ファイル／アクションメニューで「配信テンプレートを実行」]**&#x200B;を選択することもできます。

   ![配信テンプレートのリストで、「配信テンプレートを実行」メニューオプションが選択されている](assets/execute-delivery-template.png)

1. 配信パラメーターを入力し、「**[!UICONTROL 送信]**」をクリックします。

この操作により、テンプレートに関連付けられたフォルダー内に配信が生成されます。 配信の名前は、ベースにした配信テンプレートの名前と同じになります。

## チュートリアルビデオ {#delivery-template-video}

### 配信テンプレートの設定方法

次のビデオでは、アドホック配信用のテンプレートを設定する方法について説明します。

>[!VIDEO](https://video.tv.adobe.com/v/3409248?captions=jpn&quality=12)

### 配信テンプレートのプロパティの設定方法

次のビデオでは、配信テンプレートのプロパティを設定する方法と各プロパティの詳細について説明します。

>[!VIDEO](https://video.tv.adobe.com/v/3443402?captions=jpn&quality=12)

### アドホック配信テンプレートのデプロイ方法

このビデオでは、アドホックメール配信テンプレートを導入する方法と、メール配信と配信ワークフローの違いについて説明します。

>[!VIDEO](https://video.tv.adobe.com/v/3444958?captions=jpn&quality=12)

Campaign に関するその他のハウツービデオは[こちら](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=ja){target="_blank"}で参照できます。
