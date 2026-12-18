---
title: CRM コネクタのデータ同期
description: Campaign と CRM の間のデータ管理
feature: Salesforce Integration, Microsoft CRM Integration
version: Campaign v8, Campaign Classic v7
role: Admin
level: Beginner
exl-id: 2a7ae88e-d47f-416b-84cd-986ab9be6aef
TQID: 'https://experienceleague.adobe.com/VhceB0hYF1J8cXouqmY3wgqYLkmVoBRFBVaIwa1VNr8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1663'
ht-degree: 83%
---
# Campaign と CRM の間のデータ同期 {#data-synchronization}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;自動インデックスを使用してCRMからオブジェクトをインポートする方法、データをCRMに一括でエクスポートする方法、エラーを処理する方法を説明します。これにより、エラーが発生した場合に、より高速なエクスポートを実行し、プロセスを安全に開始できます。

>[!ENDSHADEBOX]

Adobe Campaign と CRM 間のデータ同期は、**CRM コネクタ**&#x200B;ワークフローアクティビティで管理されます。

Microsoft Dynamics データを Adobe Campaign にインポートするには、次のタイプのワークフローを作成します。

![MS Dynamics ワークフローの読み込み：CRM コネクタ、エンリッチメント、重複排除、およびデータ アクティビティの更新を順番に行います](assets/ms-dyn-wf.png)

このワークフローでは、Microsoft Dynamics 経由で連絡先がインポートされ、それらが既存の Adobe Campaign データと同期され、重複する連絡先が削除され、Adobe Campaign データベースが更新されます。

**[!UICONTROL CRM コネクタ]**&#x200B;アクティビティは、データを同期するように設定する必要があります。

![CRM コネクタ アクティビティが、Microsoft Dynamics CRM、連絡先オブジェクト、リモート フィールドを使用してCRMからインポートするように設定されています](assets/crm-connector-ms-dyn.png)

このアクティビティを使用すると、次のことができます。

* CRM からのインポート - [詳細情報](#importing-from-the-crm)
* CRM へのエクスポート - [詳細情報](#exporting-to-the-crm)
* CRM で削除されたオブジェクトのインポート - [詳細情報](#importing-objects-deleted-in-the-crm)
* CRM 内のオブジェクトの削除 - [詳細情報](#deleting-objects-in-the-crm)

![CRMからのインポート、CRMへのエクスポート、CRMで削除されたオブジェクトのインポートおよびオブジェクトの削除を含むCRM コネクタの種類リスト &#x200B;](assets/crm-remote-op.png)

同期の設定対象となる CRM に対応する外部アカウントを選択し、同期するオブジェクト（アカウント、オポチュニティ、リード、連絡先など）を選択します。

連絡先が選択されたSalesforce CRMの![CRM コネクタ リモート オブジェクト リスト &#x200B;](assets/crm-remote-obj.png)

このアクティビティの設定は、実行するプロセスによって異なります。 次に、様々な設定について詳しく説明します。

## CRM からのインポート {#importing-from-the-crm}

データを CRM 経由で Adobe Campaign にインポートするには、次のタイプのワークフローを作成する必要があります。

![Users CRM Connector、Select フォルダー、User updateを使用してワークフローを読み込み、最後のUser update アクティビティを保存](assets/crm-wf-import.png)

1. 「**[!UICONTROL CRM からインポート]**」操作を選択します。
1. 「**[!UICONTROL リモートオブジェクト]**」ドロップダウンリストから、インポートするオブジェクトを選択します。 このオブジェクトは、コネクタの設定時に Adobe Campaign で作成されたテーブルのいずれかと一致します。
1. 「**[!UICONTROL リモートフィールド]**」セクションで、インポートするフィールドを入力します。

   フィールドを追加するには、ツールバーの「**[!UICONTROL 追加]**」ボタンをクリックし、「**[!UICONTROL 式を編集]**」アイコンをクリックします。

   必要に応じて、「**[!UICONTROL コンバージョン]**」列のドロップダウンリストを使用してデータフォーマットを変更します。 使用可能なコンバージョンタイプについて詳しくは、[データフォーマット](#data-format)を参照してください。

   >[!CAUTION]
   >
   >CRM と Adobe Campaign のオブジェクトをリンクするには、CRM でのレコードの識別子が必須です。 これは、ボックスが承認されると自動的に追加されます。
   >
   >増分データインポートの場合は、CRM 側での最終変更日も必須です。

1. 必要に応じて、インポートするデータをフィルターすることもできます。 そのためには、「**[!UICONTROL フィルターを編集...]**」リンクをクリックします。

   次の例では、2021年11月1日以降にアクティビティが記録された連絡先のみが Adobe Campaign によってインポートされます。

   ![CRM コネクタの読み込みに関して、2021年12月1日以降の最後のアクティビティを条件とするフィルターを編集ダイアログ &#x200B;](assets/crm-task-import-filter.png)

   >[!CAUTION]
   >
   >データフィルタリングモードに関連する制限については、[&#x200B; フィルターデータ &#x200B;](#filtering-data)で詳しく説明しています。

1. 「**[!UICONTROL 自動インデックスを使用...]**」オプションを使用すると、CRM と Adobe Campaign の間の増分オブジェクト同期を、日付と最終変更日に応じて自動的に管理できます。

   詳しくは、[変数の管理](#variable-management)を参照してください。

### 変数の管理 {#variable-management}

「**[!UICONTROL 自動インデックス]**」オプションを有効にすると、前回のインポート以降に変更されたオブジェクトのみを収集できます。

![自動インデックスオプション、オプション名およびインデックスフィールド LastReferencedDate](assets/use-auto-index.png)を使用した自動インデックスダイアログの使用

最後の同期の日付が、設定ウィンドウで指定したオプションに保存されます。デフォルトでは、**LASTIMPORT_&lt;%=instance.internalName%>_&lt;%=activityName%>** です。

>[!NOTE]
>
>このメモは、一般的な **[!UICONTROL CRM コネクタ]**&#x200B;アクティビティにのみ適用されます。 他の CRM アクティビティの場合、プロセスは自動です。
>
>このオプションは、**[!UICONTROL 管理]**／**[!UICONTROL プラットフォーム]**／**[!UICONTROL オプション]**&#x200B;を使用して手動で作成および設定する必要があります。 これはテキストオプションである必要があり、その値は **`yyyy/MM/dd hh:mm:ss`** 形式に一致する必要があります。
> 
>以降のインポートではこのオプションを手動で更新する必要があります。

最新の変更を識別するために考慮するリモート CRM フィールドを指定できます。

デフォルトでは、次のフィールドが（指定した順序で）使用されます。

* Microsoft Dynamics の場合：**modifiedon**。
* Salesforce.com の場合：**LastModifiedDate**、**SystemModstamp**。

「**[!UICONTROL 自動インデックス]**」オプションをオンにすると、**[!UICONTROL JavaScript コード]**&#x200B;タイプのアクティビティによって、同期ワークフローで使用できる 3 つの変数が生成されます。 これらのアクティビティは、次のとおりです。

* **vars.crmOptionName**：最後のインポート日を含むオプションの名前。
* **vars.crmStartImport**：最後のデータインポートの開始日（この日を含む）。
* **vars.crmEndDate**：最後のデータインポートの終了日（この日を含まない）。

  >[!NOTE]
  >
  >これらの日付は、**`yyyy/MM/dd hh:mm:ss`** 形式で表示されます。

### データのフィルタリング {#filtering-data}

様々な CRM で効率的に操作を行うために、次のルールを使用してフィルターを作成する必要があります。

* 各フィルターレベルでは、1 つのタイプの演算子のみを使用できます。
* AND NOT 演算子はサポートされていません。
* 比較は、null 値（「空である」／「空でない」タイプ）または数値にのみ関係します。 つまり、値（右側の列）が評価され、この評価の結果は数値である必要があります。 したがって、JOIN タイプの比較はサポートされていません。
* 右側の列の値は、JavaScript で評価されます。
* JOIN 比較はサポートされていません。
* 左側の列の式は、フィールドである必要があります。 複数の式の組み合わせ、数値などは使用できません。

### 並べ替え順 {#order-by}

Microsoft Dynamics および Salesforce.com では、インポートされるリモートフィールドを昇順または降順で並べ替えることができます。

そのためには、「**[!UICONTROL 並べ替え順]**」リンクをクリックし、列をリストに追加します。

リストでの列の順序が、並べ替え順です。

![&#x200B; ダイアログによる並べ替えレベル__cの降順で並べ替え、次にMailingCity](assets/crm-import-order.png)

### レコード識別 {#record-identification}

CRM に含まれる（フィルターされた可能性がある）要素をインポートするのではなく、ワークフローで事前に計算された母集団を使用できます。

そのためには、「**[!UICONTROL アップストリームを計算した母集団を使用]**」オプションを選択し、リモート識別子を含むフィールドを指定します。

次に、インポートするインバウンドの母集団のフィールドを次に示すように選択します。

![CRM コネクタ （上流で計算された母集団を使用）が選択され、リモート フィールド AccountIdとId](assets/use-population-calc-upstream.png)

## CRM へのエクスポート {#exporting-to-the-crm}

Adobe Campaign のデータを CRM にエクスポートして、その内容全体を CRM データベースにコピーします。

データを CRM にエクスポートするには、次のタイプのワークフローを作成します。

![CRM書き出しワークフロー：スケジューラー、書き出すリードに対するクエリ、リード MsCrm コネクタの書き出しとリードの更新](assets/crm-export-diagram.png)

1. 「**[!UICONTROL CRM にエクスポート]**」操作を選択します。
1. 「**[!UICONTROL リモートオブジェクト]**」ドロップダウンリストに移動し、エクスポートするオブジェクトを選択します。 このオブジェクトは、コネクタの設定時に Adobe Campaign で作成されたテーブルのいずれかと一致します。

   >[!CAUTION]
   >
   >**[!UICONTROL CRM コネクタ]**&#x200B;アクティビティのエクスポート機能では、CRM 側のフィールドを挿入または更新できます。 CRM でのフィールド更新を有効にするには、リモートテーブルのプライマリキーを指定します。 キーがない場合、データは更新ではなく、挿入されます。

1. より高速なエクスポートを実行する必要がある場合は、「**[!UICONTROL バッチでのエクスポート]**」オプションをオンにします。

   ![CRM コネクタが「バッチで書き出し」オプションを選択して「CRMに書き出し」に設定されています](assets/crm-export-batch.png)

1. 「**[!UICONTROL マッピング]**」セクションで、「**[!UICONTROL 新規]**」をクリックし、エクスポートされるフィールドと CRM でのそれらのマッピングを指定します。

   フィールドを追加するには、ツールバーの「**[!UICONTROL 追加]**」ボタンをクリックし、「**[!UICONTROL 式を編集]**」アイコンをクリックします。

   >[!NOTE]
   >
   >フィールドに一致が定義されていない場合、値は更新できません。これらは CRM に直接挿入されます。

   必要に応じて、「**[!UICONTROL コンバージョン]**」列のドロップダウンリストを使用してデータフォーマットを変更します。 使用可能なコンバージョンタイプについて詳しくは、[データフォーマット](#data-format)を参照してください。

   >[!NOTE]
   >
   >エクスポートされるレコードのリストとエクスポートの結果は、ワークフローが終了または再開されるまでアクセス可能な一時ファイルに保存されます。 これにより、エラーが発生した場合に、プロセスを安全に開始できます。

## その他の設定 {#additional-configurations}

### データフォーマット {#data-format}

CRM へのインポートまたは CRM からのインポート中にデータフォーマットを変換できます。

そのためには、適用する変換を対応する列で選択します。

![&#x200B; コンバージョンリストのリモートフィールド CreatedDate: デフォルト、日付のみ、時間オフセットなし、コピー/ペースト &#x200B;](assets/crm-task-import.png)

「**[!UICONTROL デフォルト]**」モードでは、自動データ変換が適用されます。ほとんどの場合、これはデータのコピー／貼り付けと同じです。 ただし、タイムゾーン管理が適用されます。

その他の使用可能な変換は、次のとおりです。

* **[!UICONTROL 日付のみ]**：日付 + 時刻タイプのフィールドは削除されます。
* **[!UICONTROL 時間オフセットなし]**：デフォルトモードで適用されるタイムゾーン管理がキャンセルされます。
* **[!UICONTROL コピー／貼り付け]**：文字列などの生データが使用されます（変換なし）。

### エラー処理 {#error-processing}

データのインポートまたはエクスポートのフレームワーク内で、エラーおよび却下に対して特定のプロセスを適用できます。 これを行うには、「**[!UICONTROL 動作]**」タブの「**[!UICONTROL ファイルで却下を保持]**」および「**[!UICONTROL エラーを処理]**」オプションをクリックします。

ファイル内の拒否を保持し、エラーを処理する![CRM コネクタの動作タブが選択されています](assets/crm-export-options.png)

これらのオプションは、関連する出力トランジションを追加します。

エラー、「OK」、「却下」、「アウトバウンドトランジションを続行」が表示されたワークフローの![CRM コネクタのアクティビティ &#x200B;](assets/crm-export-transitions.png)

次に、関連するアクティビティを挿入して、データを処理します。 例えば、**待機**&#x200B;アクティビティを追加し、エラーの再試行をスケジュールします。

「**[!UICONTROL 却下]**」出力トランジションでは、エラーメッセージおよびコードに関連する特定の列を含む出力スキーマにアクセスできます。 Salesforce.com の場合、この列は **errorSymbol**（エラーコードとは別のエラー記号）、**errorMessage**（エラーコンテキストの説明）です。

## CRM で削除されたオブジェクトのインポート {#importing-objects-deleted-in-the-crm}

CRM で削除されたオブジェクトを Adobe Campaign にインポートできます。

1. 「**[!UICONTROL CRM で削除されたオブジェクトをインポート]**」操作を選択します。
1. **[!UICONTROL リモートオブジェクト]**&#x200B;ドロップダウンリストに移動し、プロセスの対象となるオブジェクトを選択します。 このオブジェクトは、コネクタの設定時に Adobe Campaign で作成されたテーブルのいずれかと一致します。
1. 考慮する削除期間を&#x200B;**[!UICONTROL 開始日]**&#x200B;および&#x200B;**[!UICONTROL 終了日]**&#x200B;フィールドで指定します（日付を含む）。

   >[!CAUTION]
   >
   >削除期間は、CRM 固有の制限と一致している必要があります。 例えば、Salesforce.com の場合、30 日以上前に削除された要素は復元できません。

## CRM 内のオブジェクトの削除 {#deleting-objects-in-the-crm}

CRM 側でオブジェクトを削除するには、削除するリモート要素のプライマリキーを指定します。

「**[!UICONTROL 行動]**」タブで、却下の処理を有効にすることができます。 このオプションを使用すると、「**[!UICONTROL CRM コネクタ]**」アクティビティの 2 つ目の出力トランジションが生成されます。 詳しくは、[エラー処理](#error-processing)を参照してください。
