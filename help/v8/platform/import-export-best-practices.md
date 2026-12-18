---
product: campaign
title: インポートとエクスポートのベストプラクティス
description: データのインポートまたはエクスポート時に従うべきベストプラクティスについて詳しく学ぶ
feature: Data Management
version: Campaign v8, Campaign Classic v7
audience: automating
content-type: reference
topic-tags: workflow-general-operation
exl-id: 03d35202-d221-4136-aad4-00704aabb356
TQID: 'https://experienceleague.adobe.com/fHl4uUPkoQ48OuUI41YMFQK6J6X6YiIjERUeNKM0904'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '578'
ht-degree: 89%
---
# インポートとエクスポートのベストプラクティス {#import-export-best-practices}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、ワークフローテンプレート、フラットファイル形式、圧縮および差分モードの使用方法、および一貫性の管理方法を説明します。これにより、データベース内でデータの一貫性を維持し、一般的なエラーを回避できます。

>[!ENDSHADEBOX]

次に説明するいくつかのシンプルなルールに注意して従うと、データベース内のデータの一貫性を確保し、データベースの更新時またはデータのエクスポート時の一般的なエラーを避けるのに非常に有効です。

## ワークフローテンプレートの使用 {#using-import-templates}

データのインポートを目的としたワークフローのほとんどには、**[!UICONTROL ファイルの読み込み]**、**[!UICONTROL 紐付け]**、**[!UICONTROL セグメント化]**、**[!UICONTROL 重複の除外]**、**[!UICONTROL データの更新]**&#x200B;の各アクティビティが含まれている必要があります。

ワークフローテンプレートを使用すると、同様のインポートを準備したり、データベース内のデータの一貫性を確保したりするのに非常に便利です。

プロジェクトで使用されるファイルには重複はないので、多くのプロジェクトでは、インポートは「**[!UICONTROL 重複排除]**」アクティビティなしで作成されます。 複数のファイルをインポートすると、重複が発生する場合があります。 そうなると、重複排除は困難になります。 そのため、すべてのインポートワークフローで重複排除ステップを設けることは、優れた予防措置となります。

受信データは一貫性があり正しいとか、IT 部門や Adobe Campaign スーパーバイザーが対処するとは思わないでください。 プロジェクトの間、データクレンジングに留意してください。 データをインポートする際には、重複排除し、紐付けし、一貫性を維持します。

インポートの例については、[&#x200B; インポートの例](import-operations-samples.md)を参照してください。 読み込みアシスタントの使用方法については、[読み込みアシスタントと書き出しアシスタントの使用](../start/import.md)を参照してください。

## フラットファイルフォーマットの使用 {#using-flat-file-formats}

インポートで最も効率的なフォーマットは、フラットファイルです。 フラットファイルは、データベースレベルで、一括モードでインポートできます。

次に例を示します。

* 区切り記号：タブまたはセミコロン
* 最初の行はヘッダー
* 文字列の区切り記号なし
* 日付形式：`YYYY/MM/DD HH:mm:SS`

インポートするファイルの例：

```
lastname;firstname;birthdate;email;crmID
Smith;Hayden;23/05/1989;hayden.smith@example.com;124365
Mars;Daniel;17/11/1987;dannymars@example.com;123545
Smith;Clara;08/02/1989;hayden.smith@example.com;124567
Durance;Allison;15/12/1978;allison.durance@example.com;120987
```

## 圧縮の使用 {#using-compression}

可能な限り、圧縮されたファイルをインポートおよびエクスポートに使用します。 GZIP がデフォルトでサポートされています。 **[!UICONTROL ファイルの読み込み]**&#x200B;および&#x200B;**[!UICONTROL ファイルの抽出]**&#x200B;ワークフローアクティビティでは、それぞれ、ファイルのインポート時に前処理を追加したり、データ抽出時に後処理を追加したりできます。 [&#x200B; ファイルの圧縮と暗号化](compress-encrypt-files.md)の方法について説明します。

**関連トピック：**

* [データの読み込み（ファイル）アクティビティ](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=ja){target="_blank"}
* [データ抽出（ファイル）アクティビティ](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=ja){target="_blank"}

## 差分モードでのインポート {#importing-in-delta-mode}

定期的インポートは、差分モードでおこなう必要があります。 つまり、毎回、テーブル全体ではなく、新規または変更されたデータのみが Adobe Campaign に送信されるようにします。

完全インポートは、最初の読み込みにのみ使用する必要があります。

## 一貫性の維持 {#maintaining-consistency}

Adobe Campaign データベースのデータの一貫性を維持するには、次の原則に従います。

* インポートされたデータが Adobe Campaign の参照テーブルに一致する場合、ワークフローでそのテーブルと紐付けされる必要があります。 一致しないレコードは、却下される必要があります。
* インポートされたデータが常に&#x200B;**「正規化」**&#x200B;されている（メール、電話番号、ダイレクトメールアドレス）ことと、この正規化が信頼でき、何年にもわたって変更されないことを確認します。 該当しない場合、データベースに何らかの重複が現れる可能性が高く、Adobe Campaign には「あいまい」一致をおこなうツールがないので、重複を管理および削除することが非常に難しくなります。
* 重複の作成を避けるために、トランザクションデータは、紐付けキーを持ち、既存のデータと紐付けされている必要があります。
* **関連ファイルを順番どおりにインポートします**。 お互いに依存する複数のファイルでインポートが構成されている場合、ワークフローでファイルが正しい順序でインポートされていることを確認する必要があります。 あるファイルが失敗すると、他のファイルはインポートされません。
