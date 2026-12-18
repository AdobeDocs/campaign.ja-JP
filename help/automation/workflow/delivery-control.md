---
product: campaign
title: 配信コントロール
description: 配信コントロールワークフローアクティビティの詳細を説明します
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 09fe638d-5e1c-49d1-9196-6300c1e56703
TQID: 'https://experienceleague.adobe.com/C-BZfQ-iFGx5GJu1iEfUci-IJa6zBHQYkQe0Rii4agw'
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
source-wordcount: '231'
ht-degree: 77%
---
# 配信コントロール{#delivery-control}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;前のワークフローアクティビティで既に実行した手順を開始時に繰り返さないように、配信を開始、一時停止、または停止し、アウトバウンドトランジションを生成する方法を説明します。

>[!ENDSHADEBOX]

「**配信コントロール**」タイプアクションでは、配信を開始、一時停止、または中止できます。

これは、トランジション内で指定された配信、明示的に選択された配信、またはスクリプトで自動生成された配信です。 詳しくは、[配信](delivery.md)を参照してください。

![移行で指定された配信、アクションの開始と送信の移行の生成を含む配信制御アクティビティ &#x200B;](assets/edit_diffusion_act.png)

「**[!UICONTROL 開始]**」を選択した場合、アクティビティは配信の開始に必要なすべての手順を実行します（ターゲットの計算、コンテンツの準備、配信）。 これらの手順の一部が、先行のワークフローアクティビティによって実行されている場合、再度実行されることはありません。 例えば、ターゲットの推定が「**[!UICONTROL 配信]**」タイプアクティビティによって既に実行されている場合（[配信](delivery.md)を参照）、「**[!UICONTROL 配信に基づくアクション]**」アクティビティが残りの手順を開始します（コンテンツの準備と配信）。

次のオプションを使用できます。

* **[!UICONTROL アウトバウンドトランジションを生成]**

  実行の終了時に有効化される出力トランジションを生成します。 アウトバウンド配信のターゲットを取得するかどうかを選択できます。

* **[!UICONTROL エラーを処理]**

  [エラーを処理](monitor-workflow-execution.md#processing-errors)を参照してください。

## 入力パラメーター {#input-parameters}

* deliveryId

  「**[!UICONTROL トランジション内で指定]**」アクションが選択されている場合の配信 ID。
