---
product: campaign
title: 積集合
description: 積集合
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 12777107-5ccc-4f19-9dcd-8f6cade3ee98
TQID: 'https://experienceleague.adobe.com/YZ8ONYG9SwzsTKbVi7RwDkv2BIBq45DfMchcFAVr3Gw'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '493'
ht-degree: 83%
---
# 積集合{#intersection}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、積集合アクティビティを設定し、残りの母集団に対する補集合を生成し、複数のクエリの結果からリストを作成して、すべてのインバウンドアクティビティの結果に共通する母集団を抽出する方法を説明します。

>[!ENDSHADEBOX]

「**積集合**」タイプのアクティビティは、受信したターゲットの積集合からターゲットを作成します。

積集合では、インバウンドアクティビティのすべての結果に共通する母集団のみを抽出できます。 ターゲットは、受信したすべての結果から作成されます。そのため、すべての先行アクティビティは、積集合が実行される前に完了している必要があります。 このアクティビティを設定するには、結果を考慮してアクティビティのラベルとオプションを入力する必要があります。

![紐付けがキーのみに設定された積集合アクティビティ、結果ラベル、および補集合を生成オプション &#x200B;](assets/s_user_segmentation_inter.png)

積集合アクティビティの設定と使用について詳しくは、[結合データの抽出（積集合）](targeting-workflows.md#extract-joint-data--intersection-)を参照してください。

残りの母集団を処理するには、「**[!UICONTROL 補集合を生成]**」オプションをチェックします。 補集合には、すべてのインバウンドアクティビティから積集合を引いた結果の和集合が含まれます。 その後、次の図のように、追加のアウトバウンドトランジションがアクティビティに追加されます。

![2つのアウトバウンドトランジション、結果と補集合を含む積集合アクティビティ &#x200B;](assets/s_user_segmentation_inter_compl.png)

## 積集合の例 {#intersection-example}

次の例では、積集合の目的は、リストを作成するための 3 つのシンプルなクエリに共通する受信者の計算です。

1. 3 つのシンプルなクエリの後に、「**[!UICONTROL 積集合]**」タイプのアクティビティを挿入します。

   この例では、3 つのクエリはそれぞれ、「男性」、「パリに住んでいる」、「年齢が 18 歳から 30 歳」という属性をターゲットにしています。

1. 積集合を設定します。 クエリから生成された母集団に一貫したデータが含まれるので、「**[!UICONTROL キーのみ]**」紐付けメソッドを選択します。
1. クエリに追加データを入力していた場合、該当するボックスを選択することで、受信者に共通するデータのみを保持するように選択することもできます。
1. （積集合ではなく）クエリの残りのデータを使用する場合、「**[!UICONTROL 補集合を生成]**」ボックスを選択します。
1. リスト更新アクティビティを、積集合の結果の Web サイト後に追加します さらに、使用したい場合は、リスト更新を補集合へも追加できます。
1. ワークフローを実行します。 ここでは、入力された 3 つのクエリすべてを同時に当てはまる受信者は 2 人います。 補集合は、3 つのクエリのうち 1 つまたは 2 つに当てはまる最大 5 人の受信者から構成されます。

   積集合の結果は、最初のリスト更新に送られます。 補集合の使用を選択していた場合、結果は 2 番目のリスト更新にも送られます。

   ![2つのリスト更新アクティビティに結果と補集合が送信される積集合に対する3つのクエリ &#x200B;](assets/intersection_example.png)

## 入力パラメーター {#input-parameters}

* tableName
* スキーマ

各インバウンドイベントは、これらのパラメーターによって定義されるターゲットを指定する必要があります。

## 出力パラメーター {#output-parameters}

* tableName
* スキーマ
* recCount

この 3 つの値セットは、積集合によって生成されたターゲットを識別します。 **[!UICONTROL tableName]** はターゲットの識別子を記録するテーブル名、**[!UICONTROL schema]** は母集団のスキーマ（通常は **[!UICONTROL nms:recipient]**）、**[!UICONTROL recCount]** はテーブル内の要素の数です。
