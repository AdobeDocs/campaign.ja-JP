---
product: campaign
title: 匿名プロファイルへのオファーの提示（インバウンドインタラクション）
description: 匿名プロファイルにオファーを提示する方法を説明します
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
role: User, Admin
exl-id: b7a04360-f8c6-4c69-9594-2b44d3f819b7
TQID: 'https://experienceleague.adobe.com/rl7SIcS-OkMmLnxvPiEfjs51xouGSSyLJV4in-vsoCE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '519'
ht-degree: 73%
---
# 匿名インタラクション {#anonymous-interactions}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、匿名の環境を作成し、ブラウザーの履歴から訪問者を特定し、未特定の訪問者のデータを保存して、このタイプの訪問者に特化したオファーを提案する方法を説明します。

>[!ENDSHADEBOX]

## 匿名インタラクション向けの環境 {#environment-for-anonymous-interactions}

デフォルトでは、Campaign **インタラクション** モジュールには、組み込みの受信者テーブル （識別されたオファー）をターゲットとする事前設定済みの環境が付属しています。 別のテーブル（例えば、匿名オファー用の訪問者テーブルやカスタム受信者テーブル）をターゲットにする必要がある場合は、ターゲットマッピングウィザードを使用して環境を作成する必要があります。 環境について詳しくは、[こちら](interaction-env.md)を参照してください。

マッピング作成ウィザードで匿名環境を作成する場合、環境の「**[!UICONTROL 一般]**」タブにある「**[!UICONTROL 受信する匿名インタラクション専用の環境]**」ボックスが自動的にオンになります。

「**[!UICONTROL ターゲティングディメンション]**」は自動的に入力されます。 デフォルトでは、このフィールドは訪問者テーブルにリンクされます。

「**[!UICONTROL 訪問者フォルダー]**」フィールドが表示され、 **[!UICONTROL 訪問者]**&#x200B;フォルダーへのリンクが自動的に入力されます。 このフィールドでは、訪問者プロファイルを格納する場所を選択できます。

![選択した匿名インタラクションと訪問者フォルダーのフィールドを受信するための環境を含むオファー環境](assets/anonymous_environment_option.png)

>[!NOTE]
>
>1 つまたは複数のブランドを提供する匿名オファーの場合など、複数のタイプの訪問者にフィルターするには、各ブランドに環境を作成して、各環境用に&#x200B;**[!UICONTROL 訪問者]**&#x200B;タイプのフォルダーを作成する必要があります。

## 匿名インタラクション用のオファーカタログ {#offer-catalog-for-anonymous-interactions}

アウトバウンドインタラクションと同様に、インバウンドインタラクションは、カテゴリとオファーで構成されるオファーカタログに整理されます。

カテゴリとスペースを作成するには、識別された訪問者と同じプロセスを適用します。 [&#x200B; オファーカテゴリの作成](interaction-offer-catalog.md#creating-offer-categories)および[&#x200B; オファー環境の作成](interaction-env.md#create-an-offer-environment)を参照してください。

## 匿名の訪問者 {#anonymous-visitors}

匿名の訪問者が接続する際に、それらの訪問者が Cookie 識別プロセスに送信されることがあります。 この暗黙の認識は、訪問者のブラウザーの履歴に基づいています。

この手順では、Cookie から復元されたデータとデータベースのデータの比較がおこなわれます。 場合によっては、訪問者が認識される（その後、暗黙的に識別される）場合もあれば、認識されない（したがって匿名のままになる）場合もあります。

この分析を実行するには、オファースペースで、「**[!UICONTROL ブラウザー履歴に基づいて個人を暗黙的に推測]**」オプションをオンにします。

![選択したブラウザー履歴オプションに基づいて、個人を暗黙的に識別するスペースを提供する](assets/identification_anonymous_visitors.png)

## 識別されていない匿名訪問者の処理 {#processing-unidentified-anonymous-visitors}

分析の結果、匿名の訪問者が識別されなかった場合、そのデータを所定のスペースに格納できます。 これにより、指定したタイポロジルールに合致する、特にこのタイプの訪問者向けのオファーを提案できます。

コンタクト先を識別できる要素がない場合や、暗黙的な推測が可能なコンタクト先に識別済みオファーを提案する意思がない場合は、匿名環境のフォールバックを実行できます。

それには、「**[!UICONTROL 個人が識別されなかった場合、匿名環境にフォールバックします]**」をオンにして、オファースペースを指定する際に、「**[!UICONTROL リンクされた匿名スペース]**」で識別されない訪問者専用の環境を指定します。

![匿名の環境にフォールバックするオプションを選択し、リンクされた匿名スペース フィールドを使用してスペースを提供する](assets/anonymous_to_anonymous_environment.png)
