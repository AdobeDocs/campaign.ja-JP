---
title: デフォルトの受信者テーブルの変更
description: カスタム受信者テーブルの使い方を学ぶ
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '698'
ht-degree: 10%
---
# カスタム受信者テーブルの使用{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**このページ：** Campaign データベースとの間で更新ストリームを回避できるように、カスタム受信者テーブルを使用するタイミング、インスタンスの設定方法、および適用される推奨事項と制限事項について説明します。

>[!ENDSHADEBOX]

Adobe Campaign には、ビルトインのプロファイルテーブル **nmsRecipient** が付属しています。 このテーブルには、拡張が容易な定義済みのフィールドとテーブルが多数含まれています。 このテーブルについて詳しくは、[組み込みプロファイルテーブル &#x200B;](datamodel.md#ootb-profiles)を参照してください。

組み込みのテーブル拡張機能は柔軟性を提供しますが、未使用のフィールドやリンクを削除することはできません。 その結果、Campaignの組み込み受信者テーブル構造とデータモデルが大きく異なる場合や、多数のプロファイルがある場合は、カスタム受信者テーブルを使用することをお勧めします。  ただし、この方法を実装する際には注意が必要です。

カスタム（または外部）受信者テーブルを使用すると、Campaignは外部データベースのデータを配信用のプロファイルのセットとして処理できます。 これにより、次のことが可能になります。

* Campaign データベースとの間で更新ストリームを実行しないでください。このテーブルのデータは、それをホストするデータベースエンジンを通じて直接更新できます。
* 既存のデータベースで動作するプロセスは変更しないでください。
* 非標準の構造を持つプロファイルデータベースを使用し、1つのインスタンスを使用して、様々な構造を持つ様々なテーブルに保存されたプロファイルに配信します。
* Campaign データベースが更新されたときに変更やメンテナンスを行わないようにします。
* ほとんどのフィールドが必要ない場合や、データベースモデルが受信者の中央に配置されていない場合は、組み込みの受信者テーブルを使用しないでください。 多数のプロファイルを使用すると、フィールドが少ないテーブルの方が効率的です。

このセクションで提示される資料を理解するには、画面とスキーマデザインの原則に関する十分な知識が必要です。

## インスタンスの設定 {#configure-custom-recipient}

次のページでは、Campaignでテーブルをマッピングするための重要なポイント、任意のテーブルに基づいて配信を実行するために適用する設定、および組み込みの受信者テーブルで使用可能なインターフェイスと同じくらい実用的なインターフェイスをユーザーにクエリする方法について説明します。

* [スキーマの特性](../configuration/schema-characteristics.md)
* [ターゲットマッピング](../configuration/target-mapping.md)
* [インターフェイスの設定](../configuration/configuring-the-interface.md)
* [シードアドレス](../configuration/seed-addresses.md)
* [フィルターの作成](../configuration/creating-filters.md)
* [ワークフローを使用したプロファイルリストの作成](../configuration/creating-a-profile-list-with-a-workflow.md)
* [ワークフローの管理](../configuration/managing-workflows.md)
* [レポートの管理](../configuration/managing-reports.md)

## 推奨事項と制限事項 {#recommendations-and-limitations}

カスタム受信者テーブルの使用には、次の制限があります。

* Campaignでは、同じブロードログやトラッキングログスキーマにリンクされた、ターゲティングスキーマと呼ばれる複数の受信者スキーマはサポートされていません。 そうしなければ、その後のデータ調整に異常が生じる可能性があります。

  以下の図は、カスタム受信者スキーマごとに必要なリレーショナル構造の詳細を示しています。

  ![](assets/custom_recipient_limitation.png)

  私たちがお勧めします：

  * **[!UICONTROL nms:BroadLogRcp]**&#x200B;および&#x200B;**[!UICONTROL nms:TrackingLogRcp]** スキーマを標準の&#x200B;**[!UICONTROL nms:Recipientschema]**&#x200B;に割り当てます。 これらの2つのログテーブルは、追加のカスタム受信者テーブルにリンクしないでください。
  * 新しいカスタム受信者スキーマごとに、専用のカスタムブロードログとトラッキングログスキーマを定義します。 これは、ターゲットマッピングを設定するときに自動的に実行できます。 [&#x200B; ターゲットマッピング &#x200B;](../configuration/target-mapping.md)を参照してください。

* 製品で提供されている標準の&#x200B;**[!UICONTROL サービスとサブスクリプション]**&#x200B;は使用できません。 したがって、[このセクション &#x200B;](../start/subscriptions.md)で詳細に説明されている全体的な操作は適用できません。

* **[!UICONTROL visitor]** テーブルのリンクが機能しません。 **[!UICONTROL ソーシャルマーケティング]** モジュールを使用するには、正しいテーブルを参照するようにストレージ手順を設定する必要があります。 同様に、参照関数を使用する場合は、標準の初期メッセージ転送テンプレートを適応させる必要があります。

* リストにプロファイルを手動で追加することはできません。 したがって、[このセクション &#x200B;](../audiences/create-audiences.md)で説明した手順は、追加の設定なしでは適用できません。

  >[!NOTE]
  >
  >ワークフローを使用して受信者リストを作成することもできます。 ワークフローを使用したプロファイルリストの作成[を参照してください](../configuration/creating-a-profile-list-with-a-workflow.md)。

また、様々なすぐに使用できる設定で使用されるデフォルト値も確認します。使用する機能によっては、いくつかの適応を実行する必要があります。 次に例を示します。

* 特定の標準レポート、特に&#x200B;**インタラクション**&#x200B;および&#x200B;**モバイルアプリケーション**&#x200B;によって提供されるレポートは、再開発する必要があります。 [&#x200B; レポートの管理](../configuration/managing-reports.md)を参照してください。
* 特定のワークフローアクティビティのデフォルト設定では、標準受信者テーブル （**[!UICONTROL nms:recipient]**）が参照されます。 外部受信者テーブルを使用する場合は、これらの設定を変更します。 [&#x200B; ワークフローの管理](../configuration/managing-workflows.md)を参照してください。
* 標準の&#x200B;**[!UICONTROL 購読解除リンク]** パーソナライゼーションブロックを適応させる必要があります。
* 標準配信テンプレートのターゲットマッピングを変更する必要があります。
* V4 フォームは外部受信者テーブルと互換性がありません。web アプリケーションを使用する必要があります。