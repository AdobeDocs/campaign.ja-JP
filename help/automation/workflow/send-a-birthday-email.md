---
product: campaign
title: 誕生日メールの送信
description: ワークフローで誕生日のメールを送信する方法を学ぶ
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: c3a80871-e045-454c-b1ca-8f484d2e14e1
TQID: 'https://experienceleague.adobe.com/K6fvJssifUJoE7PYvXlHwmGU6oNQztCvCqAKUYNdomE'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1126'
ht-degree: 76%
---
# 誕生日メールの送信{#sending-a-birthday-email}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;誕生日が現在の日付の受信者を特定する方法、2月29日に生まれた受信者を含める方法、および誕生日に受信者にメールを送信できるように定期的な配信を作成する方法について説明します。

>[!ENDSHADEBOX]

この使用例では、リスト内の受信者に対し誕生日に繰り返しメールを送信する方法を説明します。

この使用例を設定するうえで、以下のターゲティングワークフローを作成しました。

![誕生日ワークフロー：スケジューラー、クエリ、3月1日のテスト、うるう年クエリを含むフォーク、和集合、配信。](assets/birthday-workflow_usecase_1.png)

この（日々実行される）ワークフローでは、現在の日付が誕生日であるすべての受信者を選択します。

これを行うには、キャンペーンを作成して[キャンペーンワークフロー](campaign-workflows.md)を追加します。

次に、以下の手順に従います。

## 当日が誕生日となる受信者の特定 {#identifying-recipients-whose-birthday-it-is}

ワークフローが毎日起動するように「**[!UICONTROL スケジューラー]**」アクティビティを設定したら、誕生日が現在の日付の受信者をすべて特定します。

それには、次の手順に従います。

1. ワークフローに「**[!UICONTROL クエリ]**」アクティビティをドラッグ＆ドロップし、ダブルクリックします。
1. 「**クエリを編集**」リンクをクリックし、「**[!UICONTROL フィルター条件]**」を選択します。

   ![受信者が選択され、フィルター条件がハイライト表示されたターゲティングとフィルタリングディメンションのウィンドウ。](assets/s_ncs_user_create_exp_exple00.png)

1. 「**[!UICONTROL 式]**」列の最初のセルをクリックし、**[!UICONTROL 式を編集]**&#x200B;をクリックして式エディターを開きます。

   ![空の式セルと「式を編集」ボタンが表示されたフィルター条件エディター。](assets/s_ncs_user_create_exp_exple.png)

1. 「**[!UICONTROL 詳細選択]**」をクリックして、フィルターモードを選択します。

   ![詳細選択ボタンがハイライト表示された、受信者フィールドを一覧表示するウィンドウを選択するフィールド。](assets/s_ncs_user_create_exp_exple_a.png)

1. 「**[!UICONTROL 式を使用して数式を編集]**」を選択し、「**[!UICONTROL 次へ]**」をクリックして式エディターを表示します。
1. 関数のリストで、「**[!UICONTROL 日付]**」ノードからアクセスできる「**[!UICONTROL 日]**」をダブルクリックします。 この関数は、パラメーターとして渡された日付に対応する日を表す数値を返します。

   ![編集ゾーンのDay （）と関数のリストで選択されたDay関数を使用して、式ウィンドウを編集します。](assets/s_ncs_user_create_exp_exple01.png)

1. 使用可能フィールドのリストで、「**[!UICONTROL 生年月日]**」をダブルクリックします。 エディターの上部セクションに、次の数式が表示されます。

   ```
   Day(@birthDate)
   ```

   「**[!UICONTROL 完了]**」をクリックして確定します。

1. クエリエディターで、「**[!UICONTROL 演算子]**」列の最初のセルで「**[!UICONTROL 次と等しい]**」を選択します。

   ![生年月日を式とし、演算子ドロップダウンを選択した値と等しい値で開いた条件をフィルターします。](assets/s_ncs_user_create_exp_exple02.png)

1. 次に、2 番目の列（「**[!UICONTROL 値]**」）の最初のセルをクリックし、**[!UICONTROL 式を編集]**&#x200B;をクリックして式エディターを開きます。
1. 関数のリストで、「**[!UICONTROL 日付]**」ノードからアクセスできる「**[!UICONTROL 日]**」をダブルクリックします。
1. 「**[!UICONTROL GetDate]**」関数をダブルクリックして現在の日付を取得します。

   ![Day （GetDate （））を表示する式ウィンドウを編集し、関数リストでDay関数とGetDate関数を強調表示します。](assets/s_ncs_user_create_exp_exple04.png)

   エディターの上部セクションに、次の数式が表示されます。

   ```
   Day(GetDate())
   ```

   「**[!UICONTROL 完了]**」をクリックして確定します。

1. この手順を繰り返して、現在の月に対応する誕生月を取得します。 それには、「**[!UICONTROL 追加]**」をクリックし、「**[!UICONTROL Day]**」を「**[!UICONTROL Month]**」に置き換えて手順 3 から 10 を繰り返します。

   完成したクエリは次のようになります。

   ![完全なクエリ：生年月日が現在の日付の日に等しく、生年月日が現在の日付の月に等しい。](assets/s_ncs_user_create_exp_exple03.png)

「**[!UICONTROL クエリ]**」アクティビティの結果を、「**[!UICONTROL メール配信]**」アクティビティにリンクし、リストに記載されている受信者全員に誕生日のメールを送信します。

## 2月29日に生まれた受信者を含める（オプション） {#including-recipients-born-on-february-29th--optional-}

2 月 29 日に生まれた受信者全員を含めたい場合、この使用例では、閏年かどうかに関わらず、リスト内の受信者に対し、誕生日に繰り返しメールを送信する方法を示します。

この使用例の主な実装手順は次のとおりです。

* 受信者の選択
* 閏年であるかどうかを選択
* 2 月 29 日生まれの受信者をすべて選択

この使用例を設定するうえで、以下のターゲティングワークフローを作成しました。



現在の年が&#x200B;**閏年でなく**、ワークフローが 3 月 1 日に実行された場合、2 月 29 日が誕生日の受信者すべてを選択して、受信者のリストに追加する必要があります。 その他の場合については追加のアクションは不要です。

### 手順 1：受信者の選択 {#step-1--selecting-the-recipients}

ワークフローが毎日起動するよう「**[!UICONTROL スケジューラー]**」アクティビティを設定したら、現在の日付が誕生日の受信者をすべて特定します。

>[!NOTE]
>
>今年が閏年の場合、2 月 29 日生まれの受信者すべてが自動的に対象になります。

![月+生年月日という名前のクエリ アクティビティ フィルターは、現在の日付と同じで、生年月日と生年月日が今日と一致します。](assets/birthday-workflow_usecase_2.png)

現在の日付に対応する誕生日を持つ受信者の選択については、[その日が誕生日の受信者の識別](#identifying-recipients-whose-birthday-it-is)の節で説明しています。

### 手順 2：閏年かどうかの選択 {#step-2--select-whether-or-not-it-is-a-leap-year}

「**[!UICONTROL テスト]**」アクティビティでは、今年が閏年であるかどうか、また現在の日付が 3 月 1 日であるかどうかの確認ができます。

テストの結果、今年が閏年ではなくて 2 月 29 日は存在せず、さらに現在の日付が 3 月 1 日である場合、「**[!UICONTROL TRUE]**」トランザクションが有効になり、2 月 29 日生まれの受信者が 3 月 1 日の配信に追加されます。 そうでない場合は、「**[!UICONTROL False]**」トランザクションが有効になり、3 月 1 日生まれの受信者だけが配信を受け取ります。

以下のコードを「**[!UICONTROL 詳細設定]**」タブの「**[!UICONTROL 初期化スクリプト]**」セクションにコピー＆ペーストします。

```
function isLeapYear(iYear)
{
    if(iYear/4 == Math.floor(iYear/4))
    {
        if(iYear/100 != Math.floor(iYear/100))
        {
            // Divisible by 4 only -> Leap Year
            return 1;
        }
        else
        {
            if(iYear/400 == Math.floor(iYear/400))
            {
                // Divisible by 4, 100 and 400 -> Leap year
                return 1;
            }
        }
    }
    // all others: no leap year
    return 0;
}

// Return today's date and time
var currentTime = new Date()
// returns the month (from 0 to 11)
var month = currentTime.getMonth() + 1
// returns the day of the month (from 1 to 31)
var day = currentTime.getDate()
// returns the year (four digits)
var year = currentTime.getFullYear()

// is current year a leap year?
vars.currentIsALeapYear = isLeapYear(year);

// is current date the first of march?
if(month == 3 && day == 1) {
  // today is 1st of march
vars.firstOfMarch = 1;
}
```

![isLeapYear関数を定義する初期化スクリプトを含むテスト アクティビティの「詳細」タブ。](assets/birthday-workflow_usecase_3.png)

「**[!UICONTROL 条件付き分岐]**」セクションで以下の条件を追加します。

```
vars.currentIsALeapYear == 0 && vars.firstOfMarch == 1
```

![&#x200B; タブをテストする3月1日（うるう年ではありません）。実際の条件はvars.currentIsALeapYear == 0 &amp;&amp; vars.firstOfMarch == 1.](assets/birthday-workflow_usecase_4.png)

### 手順 3：2 月 29 日生まれの全受信者の選択 {#step-3--select-any-recipients-born-on-february-29th}

**[!UICONTROL 分岐]**&#x200B;アクティビティを作成し、アウトバウンドトランジションの 1 つを&#x200B;**[!UICONTROL クエリ]**&#x200B;アクティビティとリンクします。

このクエリで、誕生日が 2 月 29 日の受信者すべてを選択します。

![2月29日に生まれた受信者を選択するクエリ：生年月日が2に等しく、生年月日が29に等しい](assets/birthday-workflow_usecase_5.png)

得られた結果を「**[!UICONTROL 和集合]**」アクティビティと結合します。

2 つの「**[!UICONTROL テスト]**」アクティビティ分岐の結果を「**[!UICONTROL メール配信]**」アクティビティとリンクして、リストに記載のすべての受信者に対し、誕生日のメールを送信します。2 月 29 日が誕生日の受信者には、閏年でない年にもメールが送信されます。

## 繰り返し配信の作成 {#creating-a-recurring-delivery-in-a-targeting-workflow}

送信する誕生日メールテンプレートに基づいて、「**繰り返し配信**」アクティビティを追加します。

>[!CAUTION]
>
>ワークフローを実行するには、キャンペーンパッケージに関するテクニカルワークフローを開始する必要があります。 詳しくは、[テクニカルワークフローのリスト](technical-workflows.md)の節を参照してください。
>
>キャンペーンに対して承認手順が有効になっている場合は、これらの手順が確認された後でのみ配信されます。 詳しくは、「ワークフロー内での承認プロセスの作成」の節を参照してください。

![誕生日ワークフロー：スケジューラー、クエリ、3月1日のテスト、うるう年クエリを含むフォーク、和集合、配信。](assets/birthday-workflow_usecase_1.png)
