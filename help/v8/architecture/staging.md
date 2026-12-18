---
title: Campaign API のステージングメカニズム
description: Campaign API のステージングメカニズム
feature: Configuration, API, FFDA
role: Developer
level: Intermediate
exl-id: 96693af9-50db-4298-ae02-c238d35e52b4
TQID: 'https://experienceleague.adobe.com/7lzQJvwlZtyuL-QAgSB1WGmiQhhQEZ66XRyiVFNqiZQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '383'
ht-degree: 63%
---
# Campaign API のステージングメカニズム

>[!BEGINSHADEBOX]

**このページでは、** カスタムスキーマを作成し、ステージングメカニズムを有効にし、データベース構造を更新して、取り込みAPIをEnterprise （FFDA）デプロイメントのローカルデータベースにリダイレクトすることでパフォーマンスを向上させる方法を説明します。

>[!ENDSHADEBOX]

[エンタープライズ（FFDA）デプロイメント](enterprise-deployment.md)のコンテキストでは、パフォーマンス（待ち時間および同時実行性）に関して、単一呼び出しの実行はお勧めしません。 非常に少ないボリュームを送信しない限り、バッチ操作&#x200B;**を使用する必要があります**。 パフォーマンスを向上させるために、取り込み API はローカルデータベースにリダイレクトされます。

一部のビルトインスキーマでは、デフォルトで、Campaign のステージング機能が有効になっています。 任意のカスタムスキーマで有効にすることもできます。 要約すると、次のようなステージングメカニズムです。

* データスキーマ構造がローカルのステージングテーブルに複製されます。
* 取り込み用の新しい API は、ローカルステージングテーブルに直接送られます。 [詳細情報](new-apis.md)
* スケジュールされたワークフローは1時間ごとにトリガーされ、データがCloud Databaseに同期されます。 [詳細情報](replication.md)

一部のビルトインスキーマ（nmsSubscriptionRcp、nmsAppSubscriptionRcp、nmsRecipient など）は、デフォルトによりステージ化されます。

Campaign Classic v7 APIは引き続き利用可能ですが、この新しいステージングメカニズムのメリットを得ることはできません。API呼び出しはCloud データベースに直接流れます。 Adobeでは、Campaign Cloud データベースの全体的なプレッシャーと待ち時間を軽減するために、新しいステージングメカニズムをできるだけ使用することをお勧めします。

>[!CAUTION]
>
>* この新しいメカニズムにより、チャネルのオプトアウト、購読の登録と解除、モバイル登録のデータ同期は、**非同期**&#x200B;になりました。
>
>* ステージングは、Cloud Database に格納されたスキーマにのみ適用されます。 レプリケートされたスキーマのステージングを有効にしないでください。 ローカルスキーマでステージングを有効にしないでください。 ステージングスキーマでステージングを有効にしないでください
>

## 実装手順 {#implement-staging}

Campaign のステージングメカニズムを特定のテーブルに実装するには、次の手順に従います。

1. Campaign クラウドデータベースでサンプルのカスタムスキーマを作成します。 この段階では、ステージングは有効になっていません。

   ```xml
   <srcSchema _cs="Sample Table (dem)" created="YYYY-DD-MM"
           entitySchema="xtk:srcSchema" img="xtk:schema.png" label="Sample Table"
           lastModified="YYYY-DD-MM HH:MM:SS.TZ" mappingType="sql" md5="XXX"
           modifiedBy-id="0" name="sampleTable" namespace="dem" xtkschema="xtk:srcSchema">
   <element autopk="true" autouuid="true" dataSource="nms:extAccount:ffda" label="Sample Table"
           name="sampleTable">
       <attribute label="Test Col 1" length="255" name="testcol1" type="string"/>
       <attribute label="Test Col 2" length="255" name="testcol2" type="string"/>
   </element>
   </srcSchema>
   ```

   カスタムスキーマの作成について詳しくは、[Campaign](../dev/create-schema.md)で新しいスキーマを作成してください。

1. データベース構造を保存して更新します。  [詳細情報](../dev/update-database-structure.md)

1. **autoStg=&quot;true&quot;** パラメーターを追加して、スキーマ定義のステージングメカニズムを有効にします。

   ```xml
   <srcSchema _cs="Sample Table (dem)" "YYYY-DD-MM"
           entitySchema="xtk:srcSchema" img="xtk:schema.png" label="Sample Table"
           lastModified="YYYY-DD-MM HH:MM:SS.TZ" mappingType="sql" md5="XXX"
           modifiedBy-id="0" name="sampleTable" namespace="dem" xtkschema="xtk:srcSchema">
   <element autoStg="true" autopk="true" autouuid="true" dataSource="nms:extAccount:ffda" label="Sample Table"
           name="sampleTable">
       <attribute label="Test Col 1" length="255" name="testcol1" type="string"/>
       <attribute label="Test Col 2" length="255" name="testcol2" type="string"/>
   </element>
   </srcSchema>
   ```

1. 変更を保存します。 新しいステージングスキーマが使用可能になります。これは、初期スキーマのローカルコピーです。

   サンプルテーブル （ステージング）用に生成されたステージングスキーマ dem:sampleTableStgの![XML ソース。初期スキーマ &#x200B;](assets/staging-mechanism.png)のローカルコピー

1. データベース構造を更新します。 ステージングテーブルが、Campaign ローカルデータベースに作成されます。
