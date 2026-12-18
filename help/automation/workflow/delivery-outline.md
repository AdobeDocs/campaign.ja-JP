---
product: campaign
title: 配信の概要
description: 配信の概要ワークフローアクティビティの詳細を説明します
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3c06b329-b2d8-4ac8-ab9b-3ab3e525d109
TQID: 'https://experienceleague.adobe.com/-uyRqPAXzP-l05tmEfq4ZcJizCiGpTfY0qu-6tQ8cU0'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '304'
ht-degree: 81%
---
# 配信の概要{#delivery-outline}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;配信の概要と予定連絡日を選択し、タイポロジルールを追加し、オファーエンジンを呼び出して、現在のキャンペーンから配信の概要で参照されているオファーを表示する方法を説明します。

>[!ENDSHADEBOX]

**配信の概要**&#x200B;では、キャンペーンワークフローに概要を使用できます。 概要は、あらかじめキャンペーン内に作成しておく必要があります。

アクティビティを設定するには、概要と計画された連絡日を任意に選択するだけです。 フィルタリングルールを追加するには、タイポロジまたはタイポロジルールを追加します。

## 例：配信の概要を使用したオファーの挿入 {#example--inserting-an-offer-via-a-delivery-outline}

キャンペーンワークフローで使用可能な&#x200B;**配信の概要**&#x200B;アクティビティでは、現在進行中のキャンペーンの配信の概要で参照されているオファーを提示できます。

>[!NOTE]
>
>**インタラクション**&#x200B;パッケージをインストールする必要があります。

1. ワークフローで、配信アクティビティを追加する前に、配信の概要アクティビティを追加します。
1. 配信の概要アクティビティで、使用する概要を指定します。
1. 配信に従って、使用可能なフィールドに入力します。
1. 次の 2 つの場合が考えられます。

   * オファーエンジンを呼び出す場合は、「**[!UICONTROL 選択する提案数を制限]**」ボックスをオンにします。 オファースペースを指定し、配信で提示される提案の数を設定します。

     オファーエンジンによって、オファーの重み付けと実施要件ルールが考慮されます。

   * このボックスをオフにすると、オファーエンジンを呼び出すことなく、配信の概要のすべてのオファーが提示されます。

   プレビューでは、配信で指定されたオファーの数が考慮されます。 ワークフローを実行する際に考慮されるのは、配信の概要で指定されたオファーの数です。

   ![&#x200B; オファーを選択した配信アウトラインアクティビティ、提案の数、オファースペース、フィルタールールテーブル &#x200B;](assets/int_compo_offre_wf1.png)
