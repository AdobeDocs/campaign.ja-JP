---
product: campaign
title: グループ管理を使用したクエリ
description: グループ管理を使用したクエリの実行方法を学ぶ
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 6fc4ef67-5d75-4c8c-8bcc-41e3ed155ca2
TQID: 'https://experienceleague.adobe.com/-OBJg0XeJowHsyunWoCdl6K434cs-p08xMFRKJmz--4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '425'
ht-degree: 71%
---
# グループ管理を使用したクエリ {#querying-using-grouping-management}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;汎用クエリエディターを開き、プライマリキー数を含む出力列を選択し、+を適用してデータをグループ化し、グループ化されたデータを選択できるようにする方法を説明します。

>[!ENDSHADEBOX]

この例では、クエリを実行して、以前の配信でターゲットとされた回数が 30 回を超えるすべてのメールドメインを検索します。

* どのテーブルを選択する必要がありますか。

  受信者テーブル (nms:recipient)

* 出力列に選択するフィールドは何ですか。

  「メールドメイン」と「プライマリキー」（カウントあり）

* データをグループ化する基準は何ですか。

  プライマリキーのカウントが 30 を超えるメールドメインを基準にします。 この操作は、「**[!UICONTROL Group by + Having]**」オプションで実行されます。 「**[!UICONTROL Group by + Having]**」では、データをグループ化し（「group by」）、グループ化した対象を選択（「having」）できます。

この例を作成するには、次の手順に従います。

1. **[!UICONTROL 汎用クエリエディター]**&#x200B;を開き、受信者テーブル（**nms:recipient**）を選択します。

   ![受信者（nms）が選択された汎用クエリエディターのドキュメントタイプ画面。](assets/query_editor_02.png)

1. **[!UICONTROL 抽出するデータ]**&#x200B;ウィンドウで、「**[!UICONTROL メールドメイン]**」フィールドおよび「**[!UICONTROL プライマリキー]**」フィールドを選択します。 「**[!UICONTROL プライマリキー]**」フィールドでカウントを実行します。

1. 「**[!UICONTROL グループを処理（GROUP BY + HAVING）]**」ボックスをオンにします。

   ![電子メールドメインとカウント（プライマリキー）列を含む画面を抽出するデータ、グループ化を処理（GROUP BY + HAVING）をオンにします。](assets/query_editor_nveau_29.png)

1. **[!UICONTROL 並べ替え]**&#x200B;ウィンドウで、メールドメインを降順で並べ替えます。 そのためには、「**[!UICONTROL 降順ソート]**」列で「**[!UICONTROL はい]**」をオンにします。 「**[!UICONTROL 次へ]**」をクリックします。

   ![&#x200B; メールドメインが並べ替えられた画面の並べ替え。並べ替え列と降順の並べ替え列が表示されます。](assets/query_editor_nveau_70.png)

1. **[!UICONTROL データのフィルター]**&#x200B;で、「**[!UICONTROL フィルター条件]**」を選択します。 **[!UICONTROL ターゲット要素]**&#x200B;ウィンドウに移動し、「**[!UICONTROL 次へ]**」をクリックします。
1. **[!UICONTROL データのグループ化]**&#x200B;ウィンドウで、「**[!UICONTROL 追加]**」をクリックして「**[!UICONTROL メールドメイン]**」を選択します。

   このデータのグループ化ウィンドウは、「**[!UICONTROL グループを処理（GROUP BY + HAVING）]**」ボックスをオンにした場合にのみ表示されます。

   ![GROUP BY句のグループ列としてメール ドメイン （@domain）を一覧表示するデータ グループ化画面。](assets/query_editor_blocklist_04.png)

1. 結果で 30 回より多くターゲットとされたメールドメインのみが返される必要があるので、**[!UICONTROL グループ化条件]**&#x200B;ウィンドウで 30 より大きいプライマリキーカウントを指定します。

   このウィンドウは、「**[!UICONTROL グループを管理（GROUP BY + HAVING）]**」ボックスをオンにした場合に表示されます。このボックスでは、グループの結果をフィルターします（HAVING）。

   HAVING句の![count （プライマリキー）が30を超える条件画面のグループ化。](assets/query_editor_blocklist_05.png)

1. **[!UICONTROL データフォーマット]**&#x200B;ウィンドウで、「**[!UICONTROL 次へ]**」をクリックします。ここでは書式設定は必要ありません。
1. データのプレビューウィンドウで、「**[!UICONTROL データのプレビューを開始]**」をクリックします。ここでは、ターゲットとされた回数が 30 回を超える 3 つの異なるメールドメインが返されます。

   ![&#x200B; プレビュー開始後、2つの電子メールドメインが返されるデータプレビュー画面。](assets/query_editor_blocklist_06.png)
