---
product: campaign
title: ワークフローの監視
description: キャンペーンワークフローの監視方法を説明します
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 362b347b-f914-4ebf-84d7-9989aef28a82
TQID: 'https://experienceleague.adobe.com/eISWAIog62CXwFXxOo2C0dMghM4xe7cJ-x9hmnfkcqw'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '814'
ht-degree: 78%
---
# ユースケース：ワークフローの監視{#supervising-workflows}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;一時停止、停止、またはエラーが発生したワークフローをモニターし、スーパーバイザーにメッセージを送信できるように、JavaScript クエリ、テスト アクティビティ、配信テンプレートを使用してモニタリング ワークフローを作成する方法について説明します。

>[!ENDSHADEBOX]

この使用例では、一連のワークフローの状態（一時停止、停止、エラーあり）を監視するワークフローの作成について詳しく説明します。

目的は次のとおりです。

* ワークフローを使用して、ビジネスワークフローの集合を管理する
* 「配信」アクティビティ経由でスーパーバイザーにメッセージを送信する

一連のワークフローの状態を監視するには、次の手順に従う必要があります。

1. 監視ワークフローの作成
1. ワークフローが一時停止、停止、エラーありの状態であるかどうかを判断するための JavaScript の記述
1. **[!UICONTROL テスト]**&#x200B;アクティビティの作成
1. 配信テンプレートの準備

>[!NOTE]
>
>ワークフローに加え、キャンペーン&#x200B;**ワークフローヒートマップ**&#x200B;を使用することで、現在実行中のワークフローの詳細を分析することができます。 詳しくは、[該当する節](heatmap.md)を参照してください。
>
>ワークフローの実行を&#x200B;**監視する方法について詳しくは、[&#x200B; ワークフローの実行を監視](monitor-workflow-execution.md)を参照してください。**

## 手順 1：監視ワークフローの作成 {#step-1--creating-the-monitoring-workflow}

監視対象のワークフローフォルダーは「**CustomWorkflows**」フォルダーです。このフォルダーは&#x200B;**管理／プロダクション／テクニカルワークフロー**&#x200B;ノードに保存されています。 このフォルダーには、ビジネスワークフローのセットが含まれています。

**監視ワークフロー**&#x200B;は、「テクニカルワークフロー」フォルダーのルートに保存されます。 使用するラベルは、「**監視**」です。

以下のスキーマは、アクティビティのシーケンスを表します。

![&#x200B; トランジションによってリンクされた開始、JavaScript コード、テスト、配信および待機アクティビティを含む監視ワークフロー](assets/uc_monitoring_workflow_overview.png)

このワークフローは次の要素から構成されます。

* 1 つの「**開始**」アクティビティ
* ビジネスワークフローフォルダーの分析をおこなう 1 つの「**JavaScript コード**」アクティビティ
* スーパーバイザーへの配信と、ワークフローの再起動をおこなう 1 つの「**テスト**」アクティビティ
* メッセージのレイアウトをおこなう 1 つの「**配信**」アクティビティ
* ワークフローの反復処理の間のリードタイムを制御する 1 つの「**待機**」アクティビティ

## 手順 2：JavaScript の記述 {#step-2--writing-the-javascript}

JavaScript コードの 1 番目の箇所は、ワークフローが「一時停止」（@state == 13）、「エラー」（@failed == 1）、「停止」（@state == 20）の状態であるかどうかを特定する&#x200B;**クエリ（queryDef）**&#x200B;に相当します。

監視対象のワークフローフォルダーの&#x200B;**内部名**&#x200B;は次の条件に基づき付与されます。

```
<condition boolOperator="AND" expr="[folder/@name] = 'Folder20'" internalId="1"/>
```

```
var strError = "";
var strPaused = "";
var strStop = "";

var queryWkfError = xtk.queryDef.create(
  <queryDef schema="xtk:workflow" operation="select">
    <select>
      <node expr="@internalName"/>
      <node expr="@state"/>
      <node expr="@label"/>
      <node expr="@failed"/>
      <node expr="@state"/>   
    </select>
    <where id="12837805386">
      <condition boolOperator="AND" expr="[folder/@name] = 'Folder20'" internalId="1"/>
        <condition boolOperator="AND" internalId="2">
          <condition boolOperator="OR" expr="@state = 20" internalId="3"/>
          <condition expr="@state = 13" internalId="4"/>
        </condition>  
    </where>
  </queryDef>
);
var ndWkfError = queryWkfError.ExecuteQuery(); 
```

JavaScript コードの 2 番目の箇所は、クエリの実行中に回復がおこなわれた場合にその状態に応じて、**各ワークフローについてのメッセージを表示します**。

>[!NOTE]
>
>作成した文字列は、ワークフローのイベント変数に読み込む必要があります。

```
for each ( var wkf in ndWkfError.workflow ) 
{
  if ( wkf.@state == 13 )  // Status 13 = paused
  {
    if ( wkf.@failed == 1 )
      strError += "<li>Workflow '" + wkf.@internalName + "' with the label '" + wkf.@label + "'</li>";
    else
      strPaused += "<li>Workflow '" + wkf.@internalName + "' with the label '" + wkf.@label + "'</li>";
  }
  
  if ( wkf.@state == 20 )  // Status 20 = stop
    strStop += "<li>Workflow '" + wkf.@internalName + "' with the label '" + wkf.@label + "'</li>";
}

vars.strWorkflowError = strError;
vars.strWorkflowPaused = strPaused;
vars.strWorkflowStop = strStop;
```

## 手順 3：「テスト」アクティビティの作成 {#step-3--creating-the--test--activity}

「テスト」アクティビティでは、配信をおこなう必要があるかどうか、「待機」アクティビティに基づき監視ワークフローで別のサイクルを実行する必要があるかどうかを判断できます。

**3 つのイベント変数、「vars.strWorkflowError」、「vars.strWorkflowPaused」、「vars.strWorkflowStop」のうち少なくとも 1 つが有効であると、**&#x200B;スーパーバイザーに配信が行われます。

![3つのワークフロー変数の長さが0で、Falseの既定値](assets/uc_monitoring_workflow_test.png)であることを確認するTrue条件でアクティビティをテストします

「待機」アクティビティは、一定間隔でワークフローの監視を再起動するよう設定することができます。 この使用例では、**待機時間は 1 時間に設定**&#x200B;されています。

![期間フィールドが1h](assets/uc_monitoring_workflow_attente.png)に設定されたアクティビティを待つ

## 手順 4：配信の準備 {#step-4--preparing-the-delivery}

「**配信**」アクティビティは、**リソース／テンプレート／配信テンプレート**&#x200B;ノードに保存されている配信テンプレートに基づき実行されます。

このテンプレートには次の内容を含める必要があります。

* **スーパーバイザーのメールアドレス**
* **パーソナライズされたテキストを挿入するための HTML コンテンツ**

  WF_Stop、WF_Error、WF_Pausedをテキスト変数としてリストしている配信テンプレートの![変数タブ &#x200B;](assets/uc_monitoring_workflow_variables_diffusion.png)

  宣言する 3 つの変数（WF_Stop、WF_Paused、WF_Error）は、3 つのワークフローイベント変数に相当します。

  これらの変数は、配信テンプレートプロパティの「**変数**」タブで宣言する必要があります。

  **ワークフローイベント変数の内容**&#x200B;を復元するには、JavaScript コードで返される値で初期化する配信に固有の変数を宣言する必要があります。

  配信テンプレートには次のコンテンツがあります。

  エラー、一時停止、停止のワークフローの見出しとvariables.WF_ タグを含む配信テンプレートの![HTML コンテンツ &#x200B;](assets/uc_monitoring_workflow_model_diffusion.png)

テンプレートが作成され承認されたら、「**配信**」アクティビティを設定して次のことをおこなう必要があります。

* 前に作成した配信テンプレートに「配信」アクティビティをリンクする
* 配信テンプレートに固有の変数にワークフローのイベント変数をリンクする

「**配信**」アクティビティをダブルクリックして、次のオプションを選択します。

* 配信：「**新規（テンプレートから作成）**」を選択し、前に作成した配信テンプレートを選択します。
* **「受信者」フィールドと「コンテンツ」フィールド**&#x200B;で「**配信で指定**」を選択します。
* 実行するアクション：「**準備と開始**」を選択します。
* 「**エラーを処理**」オプションのチェックボックスをオフにします。

  ![新しい配信アクティビティ、テンプレートから作成、配信で指定、準備して開始が選択されました](assets/uc_monitoring_workflow_optionmodel.png)

* 「**配信**」アクティビティの「**スクリプト**」タブに移動し、パーソナライゼーションフィールドメニューから 3 つの&#x200B;**文字列**&#x200B;タイプ変数を追加します。

  パーソナライゼーションメニューが表示された配信アクティビティの![&#x200B; スクリプトタブ。配信とその他のオプション &#x200B;](assets/uc_monitoring_workflow_selectlinkvariables.png)

  ![変数が選択され、値（テキスト）フィールドが強調表示された使用可能なフィールドウィンドウ &#x200B;](assets/uc_monitoring_workflow_linkvariables.png)

  これらの変数は次のように宣言します。

  ```
  delivery.variables._var[0].stringValue = vars.strWorkflowError;
  delivery.variables._var[1].stringValue = vars.strWorkflowPaused;
  delivery.variables._var[2].stringValue = vars.strWorkflowStop; 
  ```

モニタリングワークフローが起動されると、サマリーが受信者に送信されます。
