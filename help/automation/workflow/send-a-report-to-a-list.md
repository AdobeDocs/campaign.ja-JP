---
product: campaign
title: リストへのレポートの送信
description: ワークフローでリストへレポートを送信する方法を学ぶ
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 5bc576d0-cab7-4d26-a3a5-91982a00e356
TQID: 'https://experienceleague.adobe.com/d8vslZcVX8-e0GRGP4PVRB4opH11d-1B33nGO3uei3s'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '930'
ht-degree: 74%
---
# リストへのレポートの送信{#send-a-report-to-a-list}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;受信者リスト、配信テンプレート、ワークフローを作成して、毎月PDF形式でトラッキング指標レポートを生成し、受信者のリストに送信する方法を説明します。

>[!ENDSHADEBOX]

この使用例では、標準の月次「**[!UICONTROL トラッキング指標]**」レポートを PDF 形式で作成する方法と、そのレポートをリストに記載の受信者に送信する方法を詳しく説明します。

![&#x200B; スケジューラー、JavaScript コードと配信、およびindicators.pdfが添付されたメールを含む月次レポートワークフロー。](assets/use_case_report_intro.png)

この使用例の主な実装手順は次のとおりです。

* このレポートの受信者のリストを作成します。 [詳細情報](#step-1--create-the-recipient-list)。
* ワークフローを実行するたびに新しい配信を作成する配信テンプレートを作成します。 [詳細情報](#step-2--create-the-delivery-template)。
* PDF 形式でレポートを生成し、受信者のリストに送信するワークフローを作成します。 [詳細情報](#step-3--create-the-workflow)）。

## 手順 1：受信者リストの作成 {#step-1--create-the-recipient-list}

ターゲット受信者のリストを作成するには、次の手順に従います。

1. 「**[!UICONTROL プロファイルとターゲット]**」タブを参照し、「**[!UICONTROL リスト]**」リンクをクリックします。
1. 「**[!UICONTROL 作成]**」ボタンをクリックします。
1. 「**[!UICONTROL 新しいリスト]**」を選択し、レポートの送信先とする受信者のリストを新たに作成します。

リストの作成について詳しくは、[Campaignでのプロファイルオーディエンスの作成](../../v8/audiences/create-audiences.md)を参照してください。

## 手順 2：配信テンプレートの作成 {#step-2--create-the-delivery-template}

配信テンプレートを作成するには、次の手順に従います。

1. Adobe Campaign エクスプローラーで、**[!UICONTROL リソース／テンプレート／配信テンプレート]**&#x200B;ノードを参照し、「**[!UICONTROL メール配信]**」ビルトインテンプレートを複製します。

   配信テンプレートの作成について詳しくは、[配信テンプレートの操作](../../v8/send/create-templates.md)を参照してください。

1. ラベル、ターゲット（前に作成した受信者のリスト）など、テンプレートパラメーターのほか、件名、コンテンツを入力します。

   ワークフローが実行されるたびに、[手順 3：ワークフローの作成](#step-3--creating-the-workflow)で説明しているように、「**[!UICONTROL トラッキング指標]**」レポートが更新されます。

1. 配信に最新のレポートを含めるには、以下の手順で、**[!UICONTROL 計算による添付ファイル]**&#x200B;を追加する必要があります。

   * 「**[!UICONTROL 添付ファイル]**」リンクをクリックし、「**[!UICONTROL 追加]**」ボタンの横にある矢印をクリックします。 「**[!UICONTROL 計算済み添付ファイル…]**」を選択します。

     ![添付ファイルを編集ウィンドウで、追加メニューを開き、計算された添付ファイルを選択します。](assets/use_case_report_4.png)

   * 「**[!UICONTROL タイプ]**」ドロップダウンリストに移動して、最新のオプション、「**[!UICONTROL 各メッセージの配信中にファイル名を計算する（受信者のプロファイルの利用可）]**」を選択します。

     メッセージおよびラベル レポートごとに、配信中に計算されたファイル名にタイプが設定された![添付ファイル定義。](assets/use_case_report_5.png)

     「**[!UICONTROL ラベル]**」フィールドに入力された値は、最終の配信では表示されません。

   * テキストゾーンに、アクセスパスとファイルの名前を入力します。

     ![添付ファイルの定義「一般」タブ。テキストゾーンに入力されたファイルパスは「/tmp/indicators.pdf」です。](assets/use_case_report_6.png)

     >[!CAUTION]
     >
     >[手順 3：ワークフローの作成](#step-3--creating-the-workflow)で説明しているように、パスと名前は、ワークフローの **[!UICONTROL JavaScript コード]**&#x200B;タイプアクティビティに入力したものと同一でなければなりません。

   * 「**[!UICONTROL 詳細設定]**」タブを選択し、「**[!UICONTROL 送信するメールで表示されるファイル名を記述]**」チェックボックスをオンにします。 テキストゾーンに、最後の配信での添付ファイルの名前を入力します。

     ![添付ファイルの定義チェックされたファイル名と入力されたlatest-report.pdfの名前をスクリプトで表示する「詳細」タブ。](assets/use_case_report_6b.png)

## 手順 3：ワークフローの作成 {#step-3--creating-the-workflow}

このユースケースでは、次のワークフローを作成します。

![&#x200B; ワークフロー月次レポート指標：スケジューラー、JavaScript コード、配信。](assets/use_case_report_8.png)

次の 3 つのアクティビティを使用します。

* ワークフローを月に 1 回実行する&#x200B;**[!UICONTROL スケジューラー]**&#x200B;アクティビティ。
* PDF 形式でレポートを生成する **[!UICONTROL JavaScript コード]**&#x200B;アクティビティ。
* 作成済みの配信テンプレートを参照する&#x200B;**[!UICONTROL 配信]**&#x200B;アクティビティ。

ワークフローを作成するには、次の手順に従います。

1. Campaign エクスプローラーの&#x200B;**[!UICONTROL 管理／プロダクション／テクニカルワークフロー]**&#x200B;ノードを参照し、ワークフローを保存する新規フォルダーを作成します。
1. 新しいワークフローを作成します。

   ![管理/実稼動/ラベル フィールドと保存ボタンを持つテクニカルワークフローの新しいワークフローダイアログ。](assets/use_case_report_7.png)

1. まず、「**[!UICONTROL スケジューラー]**」タイプアクティビティを追加し、月の最初の月曜日にワークフローが実行されるようアクティビティを設定します。

   毎月の最初の月曜日の午前12:00:00時にトリガーを表示する![&#x200B; スケジューラーアクティビティ。](assets/use_case_report_9.png)

   スケジューラーの設定について詳しくは、[スケジューラー](scheduler.md)を参照してください。

1. 次に、「**[!UICONTROL JavaScript コード]**」タイプアクティビティを追加します。

   ![reportName、path、exportFormatおよびxtk.report.export呼び出しを定義するスクリプトを使用したJavaScript コード アクティビティ。](assets/use_case_report_10.png)

   編集ゾーンで次のコードを入力します。

   ```sql
   var reportName = "indicators";
   var path = "/tmp/indicators.pdf";
   var exportFormat = "PDF";
   var reportURL = "<PUT THE URL OF THE REPORT HERE>";
   var _ctx = <ctx _context="global" _reportContext="deliveryFeedback" />
   var isAdhoc = 0;
   
   xtk.report.export(reportName, _ctx, exportFormat, path, isAdhoc);
   ```


   次の変数を使用します。

   * **var reportName**：ダブルコーテーションで囲い、レポートの内部名を入力します。 このケースでは、「**トラッキング指標**」レポートの内部名は「deliveryFeedback」になります。
   * **var path**：ファイルの保存先のパス（「tmp//」）、ファイルに付与する名前（「deliveryFeedback」）、およびファイルの拡張子（「.pdf」）を入力します。 このケースでは、ファイル名に内部名を使用します。 それぞれの値は、ダブルコーテーションで囲い、「+」の文字で区切る必要があります。

     >[!CAUTION]
     >
     >ファイルはサーバー上に保存されている必要があります。 計算された添付ファイルの編集ウィンドウの「**[!UICONTROL 一般]**」タブと同じパスと同じ名前を入力する必要があります。詳細は、[手順2：配信テンプレートの作成](#step-2--create-the-delivery-template)）を参照してください。

   * **var exportFormat**：ファイルのエクスポートフォーマット（「PDF」）を入力します。
   * **var _ctx**（コンテキスト）：このケースでは、グローバルコンテキストに「**[!UICONTROL トラッキング指標]**」レポートを使用します。

1. 「**[!UICONTROL 配信]**」アクティビティに以下のオプションを追加して作業を終了します。

   ![配信アクティビティ：テンプレートから新しい、準備と開始、アウトバウンドトランジションとプロセスエラーのチェックを外しました。](assets/use_case_report_11.png)

   * **[!UICONTROL 配信]**：「**[!UICONTROL 新規（テンプレートから作成）]**」を選択し、前に作成した配信テンプレートを選択します。
   * 「**[!UICONTROL 受信者]**」フィールドと「**[!UICONTROL コンテンツ]**」フィールドで「**[!UICONTROL 配信で指定]**」を選択します。
   * **[!UICONTROL 実行するアクション]**：「**[!UICONTROL 準備と開始]**」を選択します。
   * 「**[!UICONTROL アウトバウンドトランジションを生成]**」オプションと「**[!UICONTROL エラーを処理]**」オプションをオフにします。

1. 変更を保存し、ワークフローを開始します。 メッセージは毎月第 1 月曜日に受信者のリストに送信され、レポートが添付されます。
