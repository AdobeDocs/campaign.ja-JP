---
product: campaign
title: 集計計算の実行
description: クエリで集計計算を実行する方法を説明します。
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 00e564b5-3c8e-45d4-b240-c872a8b8ccb6
TQID: 'https://experienceleague.adobe.com/ubtfw1irqKiD8mrRqD2L3UI-kGwhdBiSmBTjIfp-4NE'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '331'
ht-degree: 74%
---
# 集計計算の実行 {#performing-aggregate-computing}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、抽出するデータのカウントとグループ化を定義し、条件に基づいてデータをフィルタリングし、結果をプレビューして、性別などのフィールドに従って受信者をカウントできるようにする方法を説明します。

>[!ENDSHADEBOX]

この例では、横浜市に住む受信者の数を性別に基づいてカウントします。

* どのテーブルを選択する必要がありますか。

  受信者テーブル（**nms:recipient**）

* 出力列でどのフィールドを選択する必要がありますか。

  「プライマリキー」（カウントあり）と「性別」

* どのような条件に基づいて情報をフィルターしますか。

  横浜市に住む受信者を基準にします

この例を作成するには、次の手順に従います。

1. **[!UICONTROL 抽出するデータ]**&#x200B;で、（前の例で示したように）プライマリキーのカウントを定義します。 出力列に「**[!UICONTROL 性別]**」フィールドを追加します。 「**[!UICONTROL 「性別]**」列で、「グループ」オプションをオンにします。**&#x200B;** これにより、受信者は性別でグループ化されます。

   ![&#x200B; カウント（プライマリキー）と性別の列で抽出するデータ、および性別に対して「グループ」を「はい」に設定](assets/query_editor_nveau_27.png)

1. **[!UICONTROL 並べ替え]**&#x200B;ウィンドウで、「**[!UICONTROL 次へ]**」をクリックします。ここでは並べ替えは必要ありません。
1. データのフィルターを設定します。 ここでは、横浜市に住んでいる連絡先に選択を制限します。

   ![&#x200B; ターゲット要素フィルター：クエリーの概要がハイライト表示された、ロンドンに等しい都市（場所/@city）。](assets/query_editor_22.png)

   >[!NOTE]
   >
   >値では大文字と小文字を区別します。 条件に、大文字を使用せずに値 &quot;london&quot; を入力し、受信者のリストに大文字を使用した「London」という単語が含まれている場合、クエリは失敗します。

1. **[!UICONTROL データフォーマット]**&#x200B;ウィンドウで、「**[!UICONTROL 次へ]**」をクリックします。この例では書式設定は必要ありません。
1. プレビューウィンドウで、「**[!UICONTROL データのプレビューを開始]**」をクリックします。

   性別での並べ替えには、次の 3 つの異なる値があります。**2** は女性、**1** は男性 、**0** は性別が不明の場合です。 この例では、リストに女性が 10 人、男性が 16 人、性別不明が 2 人含まれています。

   ![性別の値2、1および0に対するカウント 10、16および2を表示するデータ プレビュー。](assets/query_editor_agregat_04.png)
