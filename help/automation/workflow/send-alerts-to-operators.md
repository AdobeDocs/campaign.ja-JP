---
product: campaign
title: パーソナライズされたアラートをオペレーターへ送信
description: パーソナライズされたアラートをオペレーターへ送信する方法を学ぶ
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 69%
---
# パーソナライズされたアラートをオペレーターへ送信{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、クエリ母集団をインスタンス変数に保存し、母集団の数をテストし、アラート アクティビティを設定して、オペレーターに送信されるアラートにターゲット母集団のフィールドを含めることができるようにする方法を説明します。

>[!ENDSHADEBOX]

この例では、ニュースレターを開封したがそれに含まれるリンクをクリックしなかったプロファイルの名前を記載したアラートをオペレーターに送信します。

プロファイルの氏名フィールドは&#x200B;**[!UICONTROL 受信者]**&#x200B;ターゲティングディメンションにリンクされているのに対して、**[!UICONTROL アラート]**&#x200B;アクティビティは&#x200B;**[!UICONTROL オペレーター]**&#x200B;ターゲティングディメンションにリンクされています。 結果として、2 つのターゲティングディメンション間で、紐付けを実行し、氏名フィールドを取得して、アラートアクティビティに表示するのに使用できるフィールドはありません。

このプロセスでは、次のようにワークフローを構築できます。

1. **[!UICONTROL クエリ]**&#x200B;アクティビティを使用して、データをターゲットにします。
1. **[!UICONTROL JavaScript コード]**&#x200B;アクティビティをワークフローに追加して、クエリからインスタンス変数に母集団を保存します。
1. **[!UICONTROL テスト]**&#x200B;アクティビティを使用して、母集団の数を確認します。
1. **[!UICONTROL アラート]**&#x200B;アクティビティを使用して、**[!UICONTROL テスト]**&#x200B;アクティビティの結果に応じて、オペレーターにアラートを送信します。

![&#x200B; クエリ、JavaScript コードおよびテスト アクティビティを含むワークフロー。True ブランチはアラート アクティビティにつながり、Falseから終了まで2.](assets/uc_operator_1.png)

## インスタンス変数への母集団の保存 {#saving-the-population-to-the-instance-variable}

以下のコードを **[!UICONTROL JavaScript コード]**&#x200B;アクティビティに追加します。

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

JavaScript コードがワークフロー情報に対応していることを確認します。

* **[!UICONTROL queryDef schema]** タグは、クエリアクティビティで使用されるターゲティングディメンションの名前に対応している必要があります。
* **[!UICONTROL node expr]** タグは、取得するフィールドの名前に対応している必要があります。

![queryDef スキーマ temp:queryとターゲット firstName ノードおよびlastName ノードがハイライト表示されたJavaScript コード スクリプト。](assets/uc_operator_3.png)

これらの情報を取得するには、以下の手順に従います。

1. 「**[!UICONTROL クエリ]**」アクティビティからのアウトバウンドトランジションを右クリックし、「**[!UICONTROL ターゲットを表示]**」を選択します。

   ![&#x200B; ターゲットを表示を選択したクエリ アクティビティのアウトバウンド トランジションの右クリック メニュー。](assets/uc_operator_4.png)

1. リストを右クリックして、「**[!UICONTROL リストを設定]**」を選択します。

   ![右クリックメニューを開いてリストを設定を選択したターゲットリストのレコード。](assets/uc_operator_5.png)

1. クエリターゲティングディメンションおよびフィールド名がリストに表示されます。

   ![強調表示されたクエリの一時:query ルート要素とそのターゲティングディメンション フィールドを表示する「リスト列を設定」タブ。](assets/uc_operator_6.png)

## 母集団数のテスト {#testing-the-population-count}

以下のコードを「**[!UICONTROL テスト]**」アクティビティに追加すると、ターゲットにした母集団が少なくとも 1 つのプロファイルを含んでいるかどうかを確認できます。

```
var.recCount>0
```

![条件vars.recCount>0とデフォルトのFalse ブランチを使用して、True条件付きフォークでアクティビティをテストします。](assets/uc_operator_7.png)

## アラートの設定 {#setting-up-the-alert}

これで、母集団が目的のフィールドを含むインスタンス変数に追加されたので、これらの情報を&#x200B;**[!UICONTROL アラート]**&#x200B;アクティビティに追加できます。

そのためには、「**[!UICONTROL ソース]**」タブに以下のコードを追加します。

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>**[!UICONTROL &lt;%= item.target.recipient.@fieldName %>]** コマンドを使用すると、**[!UICONTROL JavaScript コード]**&#x200B;アクティビティでインスタンス変数に保存したフィールドのいずれかを追加できます。\
>フィールドが JavaScript コードに追加されている限り、フィールドを好きな数だけ追加できます。

![&#x200B; オペレーターに割り当てられたアラートアクティビティで、保存されたアイテムをループしてファーストネームと姓を一覧表示するメッセージが表示されます。](assets/uc_operator_8.png)
