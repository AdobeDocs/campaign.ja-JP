---
product: campaign
title: web フォームページの順番の定義
description: web フォームページの順番の定義
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: c5b5c398-c13b-4ebe-88b2-8ff84741422e
TQID: 'https://experienceleague.adobe.com/G1sd0NfOozlAyvMZpi6R8IEbfr6ZHE2ibhnfttEd7J8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1014'
ht-degree: 73%
---
# web フォームページの順番の定義{#defining-web-forms-page-sequencing}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;別のページまたはフォームにジャンプを挿入する方法、テストボックスを使用する方法、およびスクリプトを追加する方法を説明します。これにより、フォームを順序付けし、ユーザーが提供する回答に応じて異なるページを表示できます。

>[!ENDSHADEBOX]

フォームには、1 つ以上のページを含めることができます。 ページ、テスト、スクリプト実行、ページジャンプ、記録の各ステップのシーケンスを記述できるダイアグラムを使用して作成されます。 グローバルダイアグラム設定モードは、キャンペーンワークフローの場合と同じです。

## 前のページと次のページについて {#about-previous-page-and-next-page}

各ページで、「**[!UICONTROL 次へ]**」または「**[!UICONTROL 前へ]**」ボタンを削除できます。 これをおこなうには、関連するページを選択し、「**[!UICONTROL 次のページを無効にする]**」または「**[!UICONTROL 前のページに戻ることを許可しない]**」オプションを選択します。

![&#x200B; ページプロパティ、一般タブ、ナビゲーションセクションで「次のページを無効にする」オプションが選択されている。](assets/s_ncs_admin_survey_no_next_page.png)

これらのボタンをリンクに置き換えることができます。 [HTML コンテンツの挿入](static-elements-in-a-web-form.md#inserting-html-content)を参照してください。

## ジャンプの挿入 {#inserting-a-jump}

**[!UICONTROL ジャンプ]**&#x200B;オブジェクトを使用すると、ユーザーが「**[!UICONTROL 次へ]**」をクリックする場合に、別のページまたは別のフォームにアクセスできます。

次のジャンプ先を設定できます。

* フォームの別のページ。 これをおこなうには、次のように、「**[!UICONTROL 内部アクティビティ]**」を選択し、目的のページを指定します。

  ![内部アクティビティが選択され、ジャンプ先のフォームページが表示されるアクティビティリストを含むジャンプダイアログ。](assets/s_ncs_admin_jump_param1.png)

* 別のフォーム。 これをおこなうには、「**[!UICONTROL 手動で指定]**」オプションを選択し、ジャンプ先のフォームを指定します。

  ![明示的に選択されたジャンプ ダイアログと、ターゲット Web アプリケーション フィールドで選択された宛先フォーム &#x200B;](assets/s_ncs_admin_jump_param2.png)

* ジャンプ先は変数に格納できます。 この場合、次に示すように、ドロップダウンリストから選択します。

  ![選択した変数に保存され、ローカル変数ドロップダウンリストが開いているジャンプ ダイアログ。](assets/s_ncs_admin_jump_param3.png)

* 「**[!UICONTROL コメント]**」タブを使用すると、オペレーターがダイアグラムのオブジェクトをクリックする際に表示される情報を入力できます。

  ![&#x200B; ジャンプ ダイアログの「コメント」タブ。このテキストは、フォーム ダイアグラムのジャンプ オブジェクトにツールチップとして表示されます。](assets/s_ncs_admin_survey_jump_comment.png)

## 例：URL のパラメーターに基づいた別のフォームへのアクセス {#example--accessing-another-form-according-to-a-parameter-of-the-url}

次の例では、承認の際に URL のパラメーターによって指定された別のフォームを表示する Web フォームを設定します。 それには、次の手順に従います。

1. フォームの最後にジャンプを挿入します。これには、**[!UICONTROL 終了]**&#x200B;ボックスを置き換えます。

   ![&#x200B; フォームの末尾にストレージの後に挿入されたジャンプ オブジェクトを含むフォーム ダイアグラム。終了ボックスを置き換えます。](assets/s_ncs_admin_survey_jump_sample1.png)

1. フォームプロパティで、ローカル変数（**next**）に格納されたパラメーター（**next**）を追加します。 ローカル変数について詳しくは、[ローカル変数へのデータの格納](web-forms-answers.md#storing-data-in-a-local-variable)で説明しています。

   ![次のパラメーターを追加するフォームプロパティパラメータータブ。次のローカル変数に保存されます。](assets/s_ncs_admin_survey_jump_sample2.png)

1. **[!UICONTROL ジャンプ]**&#x200B;オブジェクトを編集し、「**[!UICONTROL 変数に保存済み]**」オプションを選択して、ドロップダウンボックスから **next** 変数を選択します。

   ![選択した変数に保存され、ローカル変数リストで次の変数が選択された状態でダイアログをジャンプします。](assets/s_ncs_admin_survey_jump_sample3.png)

1. 配信 URL には、次のような、宛先のフォームの内部名を含める必要があります。

   ```text
   https://[myserver]/webForm/APP62?&next=APP22
   ```

   ユーザーが「**[!UICONTROL 承認]**」ボタンをクリックしたら、フォーム **APP22** が表示されます。

## フォームの別のページへのリンクの挿入 {#inserting-a-link-to-another-page-of-the-form}

フォームの別のページへのリンクを挿入できます。 これをおこなうには、**[!UICONTROL リンク]**&#x200B;タイプの静的要素をページに追加します。 詳しくは、[リンクの挿入](static-elements-in-a-web-form.md#inserting-a-link)を参照してください。

## ページの条件付き表示 {#conditional-page-display}

### 回答に応じた表示 {#display-based-on-responses}

**[!UICONTROL テスト]**&#x200B;ボックスを使用すると、フォームのページの順番に条件を設定できます。 テスト結果に応じた様々な分岐線を定義できます これにより、ユーザーが提供する回答に応じて異なるページを表示できます。

例えば、既にオンラインで注文した顧客に異なるページを表示したり、10 を超える注文をした顧客に別のページを表示したりできます。 これをおこなうには、フォームの最初のページで、ユーザーがこれまでにおこなった注文数を提示するために、**[!UICONTROL 数値]**&#x200B;タイプの入力フィールドを挿入します。

![&#x200B; フォームページ タイトル、名前、電子メールフィールド、およびWeb質問で注文する頻度を含む詳細と注文。](assets/s_ncs_admin_survey_test_ex0.png)

この情報をデータベースのフィールドに格納するか、ローカル変数を使用できます。

>[!NOTE]
>
>ストレージモードについて詳しくは、[回答ストレージフィールド](web-forms-answers.md#response-storage-fields)で説明しています。

この例では、変数を使用します。

![&#x200B; ストレージが「変数」オプションに設定され、変数「注文」が選択されたページの注文数フィールド。](assets/s_ncs_admin_survey_test_ex1.png)

フォームのダイアグラムで、条件を定義するためにテストボックスを挿入します。 各条件について、テストボックスの出力時に、新しい分岐が追加されます。

![注文+10および注文1—>9のブランチと、その条件を定義するブランチを編集ダイアログを使用して、ダイアログをテストします。](assets/s_ncs_admin_survey_test_ex2.png)

「**[!UICONTROL デフォルト分岐を有効化]**」オプションを選択して、どの条件も true でない場合のためのトランジションを追加します。 このオプションは、定義した条件によってすべての可能性がカバーされている場合は、不要です。

次に、例えば次のように、いずれかの条件が true である場合のページの順番を定義します。

![&#x200B; フォームダイアグラム：注文？ テストを行うと、新規、標準、またはゴールドのページが作成され、すべてストレージと終了に至ります。](assets/s_ncs_admin_survey_test_ex3.png)

### パラメーターに応じた表示 {#display-based-on-parameters}

また、Web フォームの初期化パラメーターに応じて、またはデータベースに格納された値に応じて、ページの順番をパーソナライズできます。 [フォーム URL パラメーター](defining-web-forms-properties.md#form-url-parameters)を参照してください。

## スクリプトの追加 {#adding-scripts}

**[!UICONTROL スクリプト]**&#x200B;オブジェクトを使用すると、JavaScript のスクリプトを直接入力し、例えばフィールドの値を修正したり、データベースからデータを取得したり、Adobe Campaign API を呼び出したりすることができます。

## 終了ページのパーソナライズ {#personalizing-the-end-page}

終了ページをダイアグラム最後に配置する必要があります。 終了ページは、ユーザーが Web フォームの「**[!UICONTROL 承認]**」ボタンをクリックすると表示されます。

このページをパーソナライズするには、「**[!UICONTROL 終了]**」をダブルクリックして、中央のエディターにページのコンテンツを入力します。

![終了ページのタイトルとコンテンツエディターでダイアログを終了し、アンケートを完了するための感謝メッセージを表示します。](assets/s_ncs_admin_survey_end_page_edit.png)

* 既存の HTML コンテンツをコピー＆ペーストできます。 これをおこなうには、**[!UICONTROL ソースコードを表示]**&#x200B;をクリックして、HTML コードを挿入します。
* 外部 URL を使用できます。これをおこなうには、対応するオプションを選択し、表示するページの URL を入力します。
