---
product: campaign
title: 増分処理クエリを使用した四半期ごとのリスト更新
description: この使用例では、増分処理クエリを使用して、受信者リストを自動更新します。
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: eedc796a-865f-47a8-8807-5980546b8adf
TQID: 'https://experienceleague.adobe.com/0C-z3NZX9SMcI4Zl2dxUKwf4l3welUfwGQijq3H5K6A'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '334'
ht-degree: 85%
---
# 増分処理クエリを使用した四半期ごとのリスト更新 {#quarterly-list-update}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、増分クエリの履歴を設定し、その定期的な実行をスケジュールし、受信者の適格性の頻度を空にできるようにリストを更新する方法を説明します。

>[!ENDSHADEBOX]

次の例では、[増分処理クエリ](incremental-query.md)を使用して、受信者リストを自動更新します。 これらの受信者は、季節ごとのマーケティングキャンペーンの一部としてターゲットされています。

季節ごとのマーケティングキャンペーンでは、季節に合ったスポーツアクティビティを季節の初めに提案します。そのため、受信者リストは四半期ごとに更新されます。 ただし、リストの受信者がこのキャンペーンのターゲット設定されるのは、9 ヶ月に 1 回のみにする必要があります。 これにより、受信者の資格取得頻度の間隔が空き、年間を通じて季節ごとに異なるアクティビティが提供されます。

![増分クエリアクティビティを持つワークフローが、その結果遷移によってリスト更新アクティビティにリンクされています](assets/incremental_query_example.png)

1. 新しいワークフローに、増分処理クエリとリスト更新アクティビティを追加します。
1. [クエリの作成](query.md#creating-a-query)で指定されているように、アクティビティの「**[!UICONTROL 増分クエリ]**」タブを設定します。
1. 「**[!UICONTROL スケジュール設定と履歴]**」タブを選択し、履歴の日数を 270 日と指定します。 この指定により、既にターゲットされた受信者は、今後 270 日間（およそ 9 ヶ月間）はターゲットされません。

   次に、「**[!UICONTROL 変更]**」ボタンをクリックします。

1. 次の季節が始まる前にリストが確実に更新されるようにするには、「**[!UICONTROL 毎月]**」を選択します。
1. 次の画面で、「3 月」、「6 月」、「9 月」、「12 月」を選択します。 毎月「20 日」を選択し、ワークフローの開始時刻を選択します。
1. 次に、クエリの有効期間を選択します。 例えば、このアクティビティを永続的にアクティブにしたい場合、「**[!UICONTROL 永続的な有効性]**」を選択します。

1. 増分処理クエリを承認した後で、[リストの更新](list-update.md)の説明に従って、リスト更新アクティビティを設定します。

このように設定しておくことで、次の季節が始まる直前にワークフローが自動的に開始されます。 リストは更新され、オファーを受ける資格のある新しい受信者が含められます。
