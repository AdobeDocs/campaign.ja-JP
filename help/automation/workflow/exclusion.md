---
product: campaign
title: 除外
description: 除外ワークフローアクティビティの詳細を説明します
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8ea831e2-8e6e-4ef0-ac05-f27ebf89ccb9
TQID: 'https://experienceleague.adobe.com/N3G0NbmUjk9fbgjKW957QneAHZ7Oy12seBK-AfO6puM'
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
source-wordcount: '449'
ht-degree: 81%
---
# 除外{#exclusion}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;除外アクティビティの設定方法、メインの受信者セットの選択方法、および補集合の生成方法を説明します。これにより、1つ以上の他のターゲットを抽出した後で、メイン ターゲットからターゲットを作成できます。

>[!ENDSHADEBOX]

「**除外**」タイプのアクティビティでは、別のターゲットを 1 つ以上抽出したメインターゲットからターゲットを作成します。

このアクティビティを設定するには、ラベルを入力してメインの受信者セットを選択します。メインセットから生成した母集団により、結果を構築できます。 メインセットおよびエントリアクティビティの最低 1 つに共通するプロファイルが除外されます。

プライマリセット、除外ルール、結果ラベルおよび補集合の生成オプションを使用した![除外アクティビティ。](assets/s_user_segmentation_exclu.png)

>[!NOTE]
>
>除外アクティビティの設定と使用について詳しくは、[母集団の除外（除外）](targeting-workflows.md#exclude-a-population--exclusion-)を参照してください。

残りの母集団を利用するには、「**[!UICONTROL 補集合を生成]**」オプションをチェックします。 補集合には、メインの入力母集団から出力母集団を引いたものが含まれます。 その後、次の図のように、追加の出力トランジションがアクティビティに追加されます。

![結果と補集合のラベルが付いた2つの送信トランジションを含む除外アクティビティ。](assets/s_user_segmentation_exclu_compl.png)

## 除外の例 {#exclusion-examples}

次の例では、年齢が 18 歳から 30 歳で、パリに住んでいる人を除く受信者のリストを作成しようとしています。

1. 2 つのクエリの後に、「**[!UICONTROL 除外]**」タイプのアクティビティを挿入して開きます。 1 番目のクエリは、パリに住んでいる受信者をターゲットにしています。 2 番目のクエリは、年齢が 18 歳から 30 歳の人をターゲットにしています。
1. メインセットを入力します。 ここでは、メインセットは **18 歳から 30 歳**&#x200B;のクエリです。 2 番目のセットに属する要素は、最終結果から除外されます。
1. 実行後に残った母集団を利用するには、「**[!UICONTROL 補集合を生成]**」オプションをチェックします。 この場合の補集合は、パリに住む 18 歳から 30 歳の受信者で構成されます。
1. 除外設定を承認してから、結果にリスト更新アクティビティを挿入します。 必要に応じて、補集合に追加のリスト更新アクティビティを挿入します。
1. ワークフローを実行します。 この例では、結果は 18 歳から 30 歳、パリに住んでいない受信者から構成され、補集合に送られます。

   ![18-30とパリ在住のクエリが除外を結果でフィードし、各クエリがリストの更新を行う場合に補完するワークフロー。](assets/exclusion_example.png)

## 入力パラメーター {#input-parameters}

* tableName
* スキーマ

各インバウンドイベントは、これらのパラメーターによって定義されるターゲットを指定する必要があります。

## 出力パラメーター {#output-parameters}

* tableName
* スキーマ
* recCount

この 3 つの値セットは、除外によって生成されたターゲットを識別します。 **[!UICONTROL tableName]** はターゲットの識別子を記録するテーブル名、**[!UICONTROL schema]** は母集団のスキーマ（通常は nms:recipient）、**[!UICONTROL recCount]** はテーブル内の要素の数です。

補集合に関連付けられたトランジションは、同じパラメーターを持ちます。
