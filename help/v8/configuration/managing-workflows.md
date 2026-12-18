---
product: campaign
title: ワークフローの管理
description: ワークフローの管理
feature: Workflows, Configuration
version: Campaign v8, Campaign Classic v7
role: Developer
exl-id: 617b0050-6b04-4c68-9f63-511baae99f41
TQID: 'https://experienceleague.adobe.com/dpHtLw4PYGg35t-ihmw9LGUSbjgeNloUhGXp9KPJaRU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '177'
ht-degree: 8%
---
# ワークフローの管理{#managing-workflows}

>[!BEGINSHADEBOX]

**このページ：** カスタム受信者テーブルに基づいてワークフローテンプレートを作成し、テンプレートに基づいて新しいワークフローで使用されるすべてのアクティビティが、追加の手動設定を必要とせずにカスタムテーブルを使用できるようにする方法を説明します。

>[!ENDSHADEBOX]

デフォルトでは、新しいワークフローは、事前設定され、受信者テーブル（nms:recipient）に基づくワークフローテンプレートに基づいています。 **Nms_DefaultRcpSchema** オプションで参照されている受信者のカスタムテーブルに基づいて自動的に作成するには、「[&#x200B; インターフェイス &#x200B;](configuring-the-interface.md)」セクションの設定を参照してください）、新しいワークフローテンプレートを作成する必要があります。

**[!UICONTROL リソース/テンプレート/ワークフローテンプレート]** ノードを使用して、新しいテンプレートを作成します。 テンプレートのプロパティで、指定されたディメンションは外部受信者テーブルと一致します。

最近作成したテンプレートに基づいて新しいワークフローを作成すると、ワークフローのグローバルターゲティングとフィルタリングディメンションに対して、パーソナライズされたテーブルがデフォルトで選択されます。

したがって、ワークフローで使用されるすべてのアクティビティは、追加の手動設定を必要とせずにカスタムテーブルを使用します。

ワークフローについて詳しくは、[この節](../../automation/workflow/about-workflows.md)を参照してください。

![](assets/cfg_external_table_workflow.png)
