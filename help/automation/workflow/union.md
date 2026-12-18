---
product: campaign
title: 和集合
description: 和集合ワークフローアクティビティの詳細を説明します
feature: Workflows, Targeting Activity
version: Campaign v8, Campaign Classic v7
exl-id: 4109e198-bf9d-4dd2-92a1-16bbadbe30e8
TQID: 'https://experienceleague.adobe.com/-P-pc2ps970pfhgXZfv8atoVKGB-vS0B8vBdrR0DLZQ'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 76%
---
# 和集合{#union}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;複数のクエリの結果を和集合アクティビティと組み合わせる方法、キーのみの紐付け方法を選択し、最終的な母集団のサイズを制限して、結果を単一のターゲットにグループ化する方法を説明します。

>[!ENDSHADEBOX]

**[!UICONTROL 和集合]**&#x200B;は、複数のインバウンドアクティビティの結果を 1 つのターゲットにグループ化します。 ターゲットは、受信したすべての結果から作成されます。そのため、すべての先行アクティビティは、和集合が実行される前に完了している必要があります。

![紐付けオプションを使用した和集合アクティビティ。生成された母集団のサイズを制限チェックボックスと結果ラベル &#x200B;](assets/s_user_segmentation_union.png)

>[!NOTE]
>
>**[!UICONTROL Union]** アクティビティの設定と使用について詳しくは、[複数のターゲットを組み合わせる（Union） &#x200B;](targeting-workflows.md#combine-several-targets--union-)を参照してください。

## 和集合の例 {#union-example}

次の例では、リストを更新するために、2 つのクエリからの結果が結合されています。 2 つのクエリは、受信者をターゲットにしています。 このため、結果は同じテーブルに基づいています。

1. 「**[!UICONTROL 和集合]**」タイプのアクティビティを、2 つのクエリの直後、リストの更新タイプアクティビティの前に挿入してから開きます。
1. ラベルを入力できます。
1. この例では、クエリから生成された母集団に一貫したデータが含まれるので、「**[!UICONTROL キーのみ]**」紐付けメソッドを選択します。
1. クエリのために追加データを追加した場合、共有されているデータのみを保持するように指定できます。
1. 最終的な母集団のサイズを制限したい場合は、「**[!UICONTROL 生成された母集団のサイズを制限]**」オプションを選択します。

   受信者の最大数を入力するか、母集団が優先されるクエリを選択することによって、この最終的な数を指定します。

1. **[!UICONTROL 和集合]**&#x200B;アクティビティを承認してから、[リスト更新](list-update.md)アクティビティを設定します。
1. ワークフローを開始します。 結果数が表示され、リスト更新アクティビティ内に定義されたリストが作成または更新されます。 このリストには、両方のクエリのための受信者のセット、または該当する場合は前述の手順で定義した数が含まれます。

   ![2つのクエリが和集合アクティビティをフィードし、5つの結果がリスト更新アクティビティに出力されるワークフロー](assets/union_example.png)

## 入力パラメーター {#input-parameters}

* tableName
* スキーマ

各インバウンドイベントは、これらのパラメーターによって定義されるターゲットを指定する必要があります。

## 出力パラメーター {#output-parameters}

* tableName
* スキーマ
* recCount

この 3 つの値セットは、和集合によって生成されたターゲットを識別します。 **[!UICONTROL tableName]** はターゲットの識別子を記録するテーブル名、**[!UICONTROL schema]** は母集団のスキーマ（通常は nms:recipient）、**[!UICONTROL recCount]** はテーブル内の要素の数です。
