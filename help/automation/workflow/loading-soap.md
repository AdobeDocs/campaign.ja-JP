---
product: campaign
title: 読み込み（SOAP）
description: 読み込み（SOAP）
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 21c42a36-9a50-49b8-8a07-b041ba8b2026
TQID: 'https://experienceleague.adobe.com/CBO5ddwOwsFclqdXq-ahz6ZMg0fXVc4L8vIruKz17j4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '339'
ht-degree: 71%
---
# 読み込み（SOAP）{#loading-soap}

>[!BEGINSHADEBOX]

**このページでは、** XMLの例またはWSDLの使用方法を説明します。識別された列を確認し、初期化、反復および最終化のスクリプトを入力して、外部データベースでFDAを介してデータを直接収集できない場合にデータを収集できるようにします。

>[!ENDSHADEBOX]

>[!CAUTION]
>
>「**読み込み（SOAP）**」アクティビティは、「**FDA（Federated Data Access）**」モジュールがインストールされている場合にのみ使用できます。 使用許諾契約書を確認してください。

外部データベースの FDA から直接データを収集できない場合は、「**読み込み（SOAP）**」アクティビティと「**データの読み込み（RDBMS）**」アクティビティとを組み合わせて使用します。

手順は以下のようになります。

1. XML の例または WSDL のどちらを使用するか選択します。

   次の例は、Message Center モジュールのテクニカルワークフローのものです。

   ![Use an example XMLを選択した状態での（SOAP）アクティビティの読み込み、結果の例、およびInitialization スクリプト &#x200B;](assets/load_soap_002.png)

1. XML の例を使用する場合は、サンプルファイルを選択してください。 ファイルが分析され、結果のサンプルが作成されます。

   WSDL を使用する場合は、該当するアクセス URL を入力してスケルトンコードを生成します。 選択したサービスと呼び出しが自動的に更新されて表示されます。

   ![WSDLを使用を選択した結果の形式、アクセス URL フィールド、スケルタルコードの生成リンク &#x200B;](assets/soap_load_003.png)

1. 「**[!UICONTROL 分析結果を表示および編集するには、ここをクリックしてください]**」を選択して、見つかった各列を指定します。

   ![特定された列を一覧表示するファイル形式ウィンドウ。選択した列のラベル、データタイプ、内部名が表示されます。](assets/soap_load_001.png)

   例を更新する場合は、「**[!UICONTROL 例を再分析]**」を選択します。

1. 行番号を識別子として使用するか、または SOAP 呼び出しでいくつの要素を返させることを指定することができます。
1. 関数に合わせて、次のタブスクリプトを入力してください。

   * **[!UICONTROL 初期化]**：SOAP 接続を確立します。
   * **[!UICONTROL 反復処理]**：SOAP サービスへの呼び出しを実行します。 この関数の戻り値は、必ず WSDL の例の記述と互換性のある XML オブジェクトになります。

     このタブのコードは、null の XML オブジェクトが返されるまで、Adobe Campaign によって繰り返し呼び出されます。

   * **[!UICONTROL 確定]**：接続を切断し、プロセス中に作成された他のリソースを解放します。
