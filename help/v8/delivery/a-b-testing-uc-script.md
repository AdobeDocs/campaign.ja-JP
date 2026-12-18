---
product: campaign
title: スクリプトの作成
description: 専用のユースケースを通じて A/B テストを実行する方法を学ぶ
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4143d1b7-0e2b-4672-ad57-e4d7f8fea028
TQID: 'https://experienceleague.adobe.com/5njTLTPfO8RPiofVJ1OFGm2-AspmmHhVTDWBPeKfJ80'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '377'
ht-degree: 90%
---
# A/B テスト：スクリプトの作成 {#step-5--creating-the-script}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、開封率が最も高い配信が復元され、そのコンテンツが最終的な配信にコピーされるように、スクリプトを作成および実装し、その選択条件を調整する方法を説明します。

>[!ENDSHADEBOX]

その他の母集団用の配信コンテンツを、スクリプトで割り出します。 このスクリプトでは、最も開封率の高い配信について情報を復元し、その内容を最終の配信にコピーします。

## スクリプトの例 {#example-of-a-script}

次のスクリプトをターゲティングワークフローでそのまま使用できます。 詳しくは、[この節](#implementation)を参照してください。

```
 // query the database to find the winner (best open rate)
   var winner = xtk.queryDef.create(
     <queryDef schema="nms:delivery" operation="get">
       <select>
         <node expr="@id"/>
         <node expr="@label"/>
         <node expr="[@operation-id]"/>
         <node expr="[@workflow-id]"/>
       </select>
       <where>
         <condition expr={"@FCP=0 and [@workflow-id]= " + instance.id}/>
       </where>
       <orderBy>
         <node expr="[indicators/@estimatedRecipientOpenRatio]" sortDesc="true"/>
       </orderBy>
     </queryDef>).ExecuteQuery()
   
   // create a new delivery object and initialize it by doing a copy of
   // the winner delivery
   var delivery = nms.delivery.create()
   delivery.Duplicate("nms:delivery|" + winner.@id)

   // append 'final' to the delivery label
   delivery.label = winner.@label + " final"

   // link the delivery to the operation to make sure it will be displayed in
   // the campaign dashboard. This attribute needs to be set manually here since 
   // the Duplicate() method has reset it to its default value => 0
   delivery.operation_id = winner.@["operation-id"]
   delivery.workflow_id = winner.@["workflow-id"]

   // adjust some delivery parameters to make it compatible with the 
   // "Prepare and start" option selected in the Delivery tab of this activity
   delivery.scheduling.validationMode = "manual"
   delivery.scheduling.delayed = 0
 
   // save the delivery in database
   delivery.save()
 
   // store the new delivery Id in event variables
   vars.deliveryId = delivery.id
```

このスクリプトの詳細については、[こちらの節](#details-of-the-script)を参照してください。

## 実装 {#implementation}

1. 「**[!UICONTROL JavaScript コード]**」アクティビティを開きます。
1. [スクリプトの例](#example-of-a-script)で提供されたスクリプトを **[!UICONTROL JavaScript コード]**&#x200B;ウィンドウにコピーします。

   ![](assets/use_case_abtesting_configscript_002.png)

1. 「**[!UICONTROL ラベル]**」フィールドに、次のようなスクリプト名を入力します。

   ```
   <%= vars.deliveryId %>
   ```

   ![](assets/use_case_abtesting_configscript_003.png)

1. 「**[!UICONTROL JavaScript コード]**」アクティビティを閉じます。
1. ワークフローの保存

## スクリプトの詳細 {#details-of-the-script}

このセクションでは、スクリプトの様々な機能とその動作モードについて詳しく説明します。

* まずはじめは、クエリです。 **queryDef** コマンドでは、ターゲティングワークフローを実行して作成した配信を「**NmsDelivery**」テーブルから復元することや、それらの配信を推定の開封率に応じて並べ替えることでき、開封率の高い配信の情報が復元されます。

  ```
  // query the database to find the winner (best open rate)
     var winner = xtk.queryDef.create(
       <queryDef schema="nms:delivery" operation="get">
         <select>
           <node expr="@id"/>
           <node expr="@label"/>
           <node expr="[@operation-id]"/>
         </select>
         <where>
           <condition expr={"@FCP=0 and [@workflow-id]= " + instance.id}/>
         </where>
         <orderBy>
           <node expr="[indicators/@estimatedRecipientOpenRatio]" sortDesc="true"/>
         </orderBy>
       </queryDef>).ExecuteQuery()
  ```

* 開封率の最も高い配信を複製します。

  ```
   // create a new delivery object and initialize it by doing a copy of
   // the winner delivery
  var delivery = nms.delivery.create()
  delivery.Duplicate("nms:delivery|" + winner.@id)
  ```

* 複製した配信のラベルを変更し、&quot;**final**&quot; という単語を追加します。

  ```
  // append 'final' to the delivery label
  delivery.label = winner.@label + " final"
  ```

* キャンペーンのダッシュボードに配信をコピーします。

  ```
  // link the delivery to the operation to make sure it will be displayed in
  // the campaign dashboard. This attribute needs to be set manually here since 
  // the Duplicate() method has reset it to its default value => 0
  delivery.operation_id = winner.@["operation-id"]
  delivery.workflow_id = winner.@["workflow-id"]
  ```

  ```
  // adjust some delivery parameters to make it compatible with the 
  // "Prepare and start" option selected in the Delivery tab of this activity
  delivery.scheduling.validationMode = "manual"
  delivery.scheduling.delayed = 0
  ```

* 配信をデータベースに保存します。

  ```
  // save the delivery in database
  delivery.save()
  ```

* 複製した配信の一意の識別子をワークフロー変数として保存します。

  ```
  // store the new delivery Id in event variables
  vars.deliveryId = delivery.id
  ```

## その他の選択基準 {#other-selection-criteria}

上記の例では、メールの開封率に応じて配信するコンテンツを選択することができます。 次のようなその他の配信固有の指標を基にすることが可能です。

* 最も高いクリックスルー率：`[indicators/@recipientClickRatio]`
* 最も高い反応率（メールの開封やメッセージのクリック）：`[indicators/@reactivity]`
* 最も低いクレーム率：`[indicators/@refusedRatio]`（sortDesc 属性には、値 false を使用）
* 最も高いコンバージョン率：`[indicators/@transactionRatio]`
* メッセージの受信後に訪問のあったページの数：`[indicators/@totalWebPage]`
* 最も低い購読解除率：`[indicators/@optOutRatio]`
* トランザクション金額: `[indicators/@amount]`.

これで、最終配信を定義できます。 [詳細情報](a-b-testing-uc-final-delivery.md)。
