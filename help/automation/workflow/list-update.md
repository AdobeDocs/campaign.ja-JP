---
product: campaign
title: リスト更新
description: リスト更新
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: abb7f777-0b4a-4bf2-bcb6-32264f340a58
TQID: 'https://experienceleague.adobe.com/jUe51eJ7c3SJn-Lggdn4mmMzpdzsfckpY1FwpbswcxI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '650'
ht-degree: 82%
---
# リスト更新{#list-update}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;受信者のリストに母集団を保存する方法、計算名を使用してリストを作成し、それをパージまたは追加して、更新のたびにリストの内容を制御できるようにする方法を説明します。

>[!ENDSHADEBOX]

「**リスト更新**」アクティビティは、受信者リストのトランジションに指定された母集団を保存します。

![指定された明示的に選択されたリスト更新アクティビティ エディター、リスト フォルダー、保存タイプ オプション &#x200B;](assets/s_user_segmentation_update_group.png)

リストは、既存のグループのリストから選択することもできます。

また、「**[!UICONTROL 必要に応じてリストを作成（名前を自動生成）]**」および「**[!UICONTROL 必要に応じてリストを作成（フォルダーおよび名前を自動生成）]**」を使用して作成することもできます。 これらのオプションにより、任意のラベルを選択してリストを作成し、リストを保存するフォルダーを後で選択できます。 ラベルは、スクリプトに動的フィールドを挿入することで自動生成できます。 異なる動的フィールドは、ラベルの右側のポップアップメニューで使用できます。

![&#x200B; リストの更新アクティビティ。必要に応じてリストを作成（計算名）を選択し、計算されたラベルスクリプトを作成します。](assets/s_user_segmentation_update_list_calc.png)

リストが既に存在する場合、「**[!UICONTROL 存在する場合、リストをパージして再利用（存在しない場合、リストに追加）]**」オプションを選択していなければ、受信者は既存のコンテンツに追加されます。 この場合、リストのコンテンツは更新前に削除されます。

作成または更新したリストで、受信者テーブル以外のテーブルを使用する場合、「**[!UICONTROL 独自のテーブルを持つリストを作成または使用]**」オプションをチェックします。

このオプションを使用するには、Adobe Campaign インスタンス内でその特定のテーブルが設定されている必要があります。

一般に、ターゲットをリストに保存することは、ワークフローの終わりを示すことになります。 このため、デフォルトでは、「**[!UICONTROL リスト更新]**」アクティビティに、アウトバウンドトランジションはありません。 アウトバウンドトランジションを追加するには、「**[!UICONTROL アウトバウンドトランジションを生成]**」オプションをチェックします。

![&#x200B; ビデオリンクの再生ボタンアイコン。](assets/do-not-localize/how-to-video.png) [&#x200B; ビデオでエクスプローラーから受信者のリストを作成する方法を確認](#video)

## 例：リストの更新 {#example--list-update}

次の例では、リスト更新アクティビティは、フランスに住む 30 歳以上の男性をターゲットにするクエリに従っています。 最初のリストは、クエリの結果から作成されます。 その後、リストがワークフローから起動されるたびに更新されます。 このリストは、例えば、ターゲティングしたキャンペーンの特典のオファーに定期的に使用できます。

1. クエリの後に「**[!UICONTROL リスト更新]**」アクティビティを直接追加し、開いて編集することができます。

   ワークフローでのクエリの作成について詳しくは、[クエリ](query.md)を参照してください。

1. アクティビティのラベルを選択する必要があります。
1. 「**[!UICONTROL 必要に応じてリストを作成（名前を自動生成）]**」オプションを選択します。このオプションでは、最初のワークフローが実行されるとリストが作成され、それ以降ワークフローが実行されるたびに更新されます。
1. リストを保存するフォルダーを選択します。
1. リストのラベルを入力します。 動的フィールドを挿入して、リストから名前を自動的に生成することもできます。 この例では、コンテンツを見つけやすくするために、リストの名前をクエリと同じにしてあります。
1. 「**[!UICONTROL 存在する場合、リストをパージして再利用（存在しない場合、リストに追加）]**」オプションを選択しておくと、ターゲティング条件に一致しない受信者は削除され、新しい受信者がリストに追加されます。
1. また、「**[!UICONTROL 独自のテーブルを持つリストを作成または使用]**」オプションも選択した状態にしておきます。
1. 「**[!UICONTROL アウトバウンドトランジションを生成]**」オプションは選択を解除します。
1. 「**[!UICONTROL OK]**」をクリックして、ワークフローを開始します。

   ![&#x200B; リスト更新アクティビティが設定され、リスト フォルダーにリスト M_WestUS_18-30が作成されます。パージと再利用はチェックされています。](assets/s_user_segmentation_update_list_calc_example.png)

   条件に一致する受信者のリストが作成または更新されます。

## 入力パラメーター {#input-parameters}

* tableName
* スキーマ

グループに保存する母集団を識別します。

## 出力パラメーター {#output-parameters}

* groupId：グループ ID。

## チュートリアルビデオ {#video}

このビデオでは、エクスプローラーから受信者のリストを作成する方法を紹介します。

>[!VIDEO](https://video.tv.adobe.com/v/27503?captions=jpn)

Campaign に関するその他のハウツービデオは[こちら](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=ja){target="_blank"}で参照できます。