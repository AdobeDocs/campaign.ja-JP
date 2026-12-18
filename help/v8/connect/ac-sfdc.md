---
title: Campaign と SFDC の連携
description: Campaign と Salesforce.com の連携方法について学ぶ
feature: Salesforce Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 1e20f3b9-d1fc-411c-810b-6271360286f9
TQID: 'https://experienceleague.adobe.com/N50ecfMFC641fveGfyxx4W9XvZgWPgddrdpj9KrCHBY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '462'
ht-degree: 81%
---
# Campaign と SFDC の連携{#crm-sfdc}

>[!BEGINSHADEBOX]

**このページ：** Salesforce データをAdobe Campaignにインポートおよびエクスポートできるように、Salesforce外部アカウントを作成し、同期するテーブルを選択し、列挙を同期する方法を説明します。

>[!ENDSHADEBOX]

Campaign v8 を **Salesforce.com** に接続するように Campaign CRM コネクタを設定する方法を説明します。

設定が完了したら、専用のワークフローアクティビティでシステム間のデータ同期を実行します。 [詳細情報](crm-data-sync.md)。

>[!NOTE]
>
>サポートされている SFDC のバージョンについて詳しくは、Campaign の[互換性マトリックス](../start/compatibility-matrix.md)を参照してください。

Salesforce データを Adobe Campaign にインポートおよびエクスポートするための専用の外部アカウントを設定するには、以下の手順に従います。

## 接続の作成{#new-sfdc-external-account}

まず、Salesforce 外部アカウントを作成する必要があります。

1. Campaign エクスプローラーの&#x200B;**[!UICONTROL 管理／プラットフォーム／外部アカウント]**&#x200B;ノードを参照し、外部アカウントを作成します。
1. 「**タイプ**」セクションの **[!UICONTROL Salesforce.com]** 外部アカウントを選択します。
1. 接続を有効にするための設定を入力します。

   ![&#x200B; アカウント、パスワード、セキュリティトークン、およびAPI バージョンのフィールドを持つSalesforce CRM外部アカウント &#x200B;](assets/sfdc-external-account.png)

   Salesforce CRM 外部アカウントを Adobe Campaign で使用できるように設定するには、次の情報を提供する必要があります。

   * Salesforce ログインを「**[!UICONTROL アカウント]**」フィールドに入力します。
   * Salesforce パスワードを入力します。
   * 「**[!UICONTROL クライアント識別子]**」フィールドは無視することができます。
   * Salesforce **[!UICONTROL セキュリティトークン]**&#x200B;をコピー＆ペーストします
   * **[!UICONTROL API バージョン]**&#x200B;を選択します。 サポートされる SFDC API のバージョンは Campaign [互換性マトリックス](../start/compatibility-matrix.md)に一覧表示されます。

1. 「**有効にする**」オプションを選択して Campaign でアカウントを有効化します。

>[!NOTE]
>
>設定を承認するには、Adobe Campaign クライアントコンソールからログオフし、再度ログオンする必要があります。

## 同期するテーブルを選択{#sfdc-create-tables}

同期するテーブルを設定できるようになりました。

1. 「**[!UICONTROL Salesforce CRM 設定ウィザード...]**」をクリックします。
1. 同期するテーブルを選択し、プロセスを開始します。
1. **[!UICONTROL 管理／設定／データスキーマ]**&#x200B;ノードで、Adobe Campaign で生成されたスキーマを確認します。

   Campaign にインポートされた **Salesforce** のスキーマの例：

   インポートされたSalesforce CRM ソース スキーマを表示する![Salesforceでデータ スキーマ リストがフィルタリングされました](assets/sfdc-schemas.png)

## 列挙の同期{#sfdc-enum-sync}

スキーマを作成したら、列挙を Salesforce から Adobe Campaign に自動的に同期することができます。

1. 「**[!UICONTROL 列挙を同期しています...]**」リンクからアシスタントを開きます。
1. Salesforce 列挙に対応する Adobe Campaign 列挙を選択します。
Adobe Campaign の列挙のすべての値を CRM の値に置き換えることができます。そのためには、**[!UICONTROL 置換]**&#x200B;列の「**[!UICONTROL はい]**」を選択します。

   ![列を置き換える](assets/sfdc-enum.png)を使用してCRM列挙をCampaign列挙にマッピングする列挙ダイアログを同期する

1. 「**[!UICONTROL 次へ]**」をクリックしてから「**[!UICONTROL 開始]**」をクリックし、列挙のインポートを開始します。

1. **[!UICONTROL 管理／プラットフォーム／列挙]**&#x200B;ノードを参照し、インポートされた値を確認します。 [Campaign インターフェイス設定](../config/ui-settings.md)の列挙について詳しく説明します。

これで Adobe Campaign と Salesforce.com が接続されました。 2 つのシステム間にデータの同期を設定できます。

Adobe Campaign データと SFDC の間でデータを同期させるには、ワークフローを作成し、**[!UICONTROL CRM コネクタ]**&#x200B;アクティビティを使用します。

データの同期について詳しくは、[このページ](crm-data-sync.md)を参照してください。

キャンペーン [の列挙管理について詳しくは、このページ &#x200B;](../config/enumerations.md)を参照してください。
