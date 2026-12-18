---
product: campaign
title: ジャンプ（開始点と終了点）
description: ジャンプ（開始点と終了点）
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: b96ebf8c-9846-44c3-bd9b-9d617e389b1c
TQID: 'https://experienceleague.adobe.com/-EMtfOTZ2xklfuPoQ9ORXe8YVOFTxYF197vrw3zT4D4'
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
source-wordcount: '188'
ht-degree: 63%
---
# ジャンプ（開始点と終了点）{#jump-start-point-and-end-point}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;開始点と終了点のジャンプを組み合わせて番号で識別する方法を説明します。これにより、複雑な図、特に交差するトランジションを持つ図の読みやすさを向上させることができます。

>[!ENDSHADEBOX]

「**[!UICONTROL ジャンプ]**」タイプのグラフィックオブジェクトは、特に、交差するトランジションを持つ複雑なダイアグラムを読みやすくするために使用されます。

ジャンプは、矢印のないトランジションです。

ジャンプは、1 つのアクティビティから別のアクティビティに、以下の図のように移動します。

![開始ポイント ジャンプが長いトランジションを置き換えるワークフローを、2つの終了ポイント ジャンプがユニオンと重複排除をフィードする位置に置き換えます。](assets/s_user_segmentation_jump_sample.png)

「開始点」タイプのトランジションごとに、それぞれ「終了点」タイプのトランジションを配置する必要があります。

同じワークフロー内に、ジャンプする開始点と終了点を複数挿入できます。 各ポイントは、パラメーターに必ず入力される番号によって識別されます。

![&#x200B; ラベル フィールドとジャンプ番号フィールドが1.](assets/s_user_segmentation_jump_in.png)に設定されたジャンプ（開始点）アクティビティ

ダイアグラムの可読性を向上させるには、ジャンプに関連付けられた画像に、そのジャンプの番号が表示されるように変更します。 [アクティビティ画像の変更](change-activity-images.md)を参照してください。
