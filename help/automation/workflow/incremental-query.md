---
product: campaign
title: 増分処理クエリ
description: 増分処理クエリワークフローアクティビティの詳細を説明します
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3e9f92c3-080f-441b-a15a-2ec9d056d1f9
TQID: 'https://experienceleague.adobe.com/tUbJMqAfHEEm-PBuyCiu4dclE-AsEUxY0nXMTJA1BBE'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '467'
ht-degree: 81%
---
# 増分クエリ{#incremental-query}

>[!BEGINSHADEBOX]

**このページでは：**&#x200B;増分クエリをスケジュールし、履歴を日数で設定して、既にターゲットになっているユーザーを除外しながら、基準に基づいてターゲットを定期的に選択できるようにする方法を説明します。

>[!ENDSHADEBOX]

増分処理クエリは、指標に基づいて定期的にターゲットを選択します。その際、過去にターゲティングされた人を除外します。

ターゲット済みの母集団は、ワークフローインスタンス別およびアクティビティ別にメモリに保存されています。例えば、同じテンプレートから開始される 2 つのワークフローは、同じログを共有しません。 一方、同じワークフローインスタンスの同じ増分処理クエリに基づく 2 つのタスクは、同じログを共有します。

増分処理クエリは、標準クエリと同じ方法で定義しますが、実行がスケジュールされる点で異なります。

**関連トピック：**

* [ユースケース：増分処理クエリを使用した四半期ごとのリストの更新](quarterly-list-update.md)
* [クエリの作成](query.md#creating-a-query)

>[!CAUTION]
>
>いずれかの増分処理クエリの実行時の結果が **0** と等しい場合、クエリのプログラムされた次回の実行まで、ワークフローは一時停止します。 このため、増分処理クエリに続くトランザクションとアクティビティが、次回の実行前に処理されることはありません。

手順は次のとおりです。

1. 「**[!UICONTROL スケジュール設定と履歴]**」タブで、「**[!UICONTROL 実行をスケジュールする]**」オプションを選択します。 一旦作成されたタスクはアクティブなままになり、クエリの実行スケジュールに指定された時間になるとトリガーされます。 ただし、このオプションを無効にした場合、**一度に全部**&#x200B;のクエリがただちに実行されます。
1. 「**[!UICONTROL 変更]**」ボタンをクリックします。

   **[!UICONTROL スケジュール編集ウィザード]**&#x200B;ウィンドウで、頻度のタイプと、イベントの繰り返し、イベントの有効期間を設定します。

   ![&#x200B; スケジュール編集ウィザード：週単位の頻度、木曜日が選択され、有効期限が有効な開始日と終了日が設定されている期間。](assets/s_user_segmentation_wizard_11.png)

1. 「**[!UICONTROL 完了]**」をクリックしてスケジュールを保存します。

   ![&#x200B; スケジュールの説明、起動時間のリスト、終了ボタンを含むスケジュール編集ウィザードの概要ページ。](assets/s_user_segmentation_wizard_valid.png)

1. 「**[!UICONTROL スケジュール設定と履歴]**」タブの下部セクションで、履歴として残す日数を選択できます。

   「![増分クエリのスケジュールと履歴」タブで「計画の実行」を選択し、「日数の履歴」フィールドを10に設定しました。](assets/edit_request_inc.png)

   * **[!UICONTROL 履歴（日数）]**

     既にターゲット済みの受信者は、ターゲットされた日から履歴の最大日数に達する日まで、ログに履歴として保持されます。 値がゼロの場合、受信者がログからパージされることはありません。

   * **[!UICONTROL 開始時に履歴を保持]**

     アクティビティが有効になったときに、ログがパージされないようにします。

   * **[!UICONTROL SQL テーブル名]**

     このパラメーターは、履歴データを保持するデフォルトの SQL テーブルをオーバーロードします。

## 出力パラメーター {#output-parameters}

* tableName
* スキーマ
* recCount

この 3 つの値セットは、クエリのターゲットとなる母集団を識別します。 **[!UICONTROL tableName]** はターゲットの識別子を記録するテーブル名、**[!UICONTROL schema]** は母集団のスキーマ（通常は nms:recipient）、**[!UICONTROL recCount]** はテーブル内の要素の数です。
