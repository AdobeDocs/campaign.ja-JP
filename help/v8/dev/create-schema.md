---
title: Campaign での新しいスキーマの作成
description: Campaign で新しいスキーマを作成する方法を説明します
feature: Schema Extension, Configuration
role: Developer
level: Intermediate, Experienced
exl-id: 796af848-b537-4b8d-a601-fe0628a1fc83
TQID: 'https://experienceleague.adobe.com/Dg-EjmzC6bY4nnsIWmEe-XE4xdWxukCbIfNBxXooGVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 73%
---
# 新しいスキーマの作成 {#create-new-schema}

>[!BEGINSHADEBOX]

**このページでは、** データスキーマノードを開き、「編集」、「プレビュー」、「ドキュメント」タブでスキーマを確認し、データベース構造を更新して対応するテーブルを生成できるように、新しいテーブルのスキーマを作成する方法を説明します。

>[!ENDSHADEBOX]

スキーマを編集、作成および設定するには、Adobe Campaign クライアントコンソールの&#x200B;**[!UICONTROL 管理／設定／データスキーマ]**&#x200B;ノードをクリックします。

>[!NOTE]
>
>ビルトインデータスキーマは、Adobe Campaign コンソールの管理者のみが削除できます。

管理、設定、およびデータスキーマノードがハイライト表示された![&#x200B; エクスプローラーツリー。](assets/schema_navtree.png)

「**[!UICONTROL 編集]**」タブには、スキーマの XML コンテンツが表示されます。

![Source スキーマエディター、「編集」タブ。名前とラベルのフィールドとスキーマ XML コンテンツが表示されます。](assets/schema_edition.png)

>[!NOTE]
>
>「名前」編集コントロールを使用すると、名前と名前空間で構成されるスキーマキーを入力できます。 スキーマのルート要素の「name」属性と「namespace」属性は、スキーマの XML 編集ゾーンで自動的に更新されます。 一部の名前空間は社内専用であることに注意してください。 [詳細情報](schemas.md#reserved-namespaces)

「**[!UICONTROL プレビュー]**」タブでは、次のように拡張スキーマが自動的に生成されます。

![Source スキーマエディター、「プレビュー」タブ。生成された拡張スキーマ XMLが表示されます。](assets/schema_edition2.png)

>[!NOTE]
>
>ソーススキーマを保存すると、拡張スキーマの生成が自動的に開始されます。

スキーマの完全な構造を確認する必要がある場合は、「**[!UICONTROL プレビュー]**」タブを使用します。 スキーマを拡張すると、そのすべての拡張を視覚化できます。 「**[!UICONTROL ドキュメント]**」タブには、補足情報として、すべてのスキーマ属性と要素、およびそのプロパティ（SQL フィールド、タイプ／長さ、ラベル、説明）が表示されます。 「**[!UICONTROL ドキュメント]**」タブは、生成されたスキーマにのみ適用されます。

## ユースケース：契約テーブルの作成 {#example--creating-a-contract-table}

次の例では、**契約**&#x200B;の新しいテーブルをデータベースに作成します。 このテーブルには、契約ごとに、所有者と共同所有者の姓と名およびメールアドレスを格納できます。

それには、テーブルのスキーマを作成し、対応するテーブルを生成するためのデータベース構造を更新する必要があります。 詳細な手順は次のとおりです。

1. Adobe Campaign ツリーの&#x200B;**[!UICONTROL 管理／設定／データスキーマ]**&#x200B;ノードを編集し、「**[!UICONTROL 新規]**」をクリックします。
1. 「**[!UICONTROL データテンプレートに新しいテーブルを作成]**」オプションを選択し、「**[!UICONTROL 次へ]**」をクリックします。

   選択したデータテンプレートに新しいテーブルを作成するデータスキーマウィザードの![&#x200B; スキーマタイプページ。](assets/create_new_schema.png)

1. テーブル名と名前空間を指定します。

   ![名前空間のケース、名前契約、ラベル、ラベル （単数）および説明が入力されたスキーマ パラメーターのページ。](assets/create_new_param.png)

   >[!NOTE]
   >
   >デフォルトでは、ユーザーが作成したスキーマは「cus」名前空間に保存されます。 詳しくは、[スキーマの ID](extend-schema.md) を参照してください。

1. テーブルの内容を作成します。 設定の見落としがないように、専用のアシスタントを使用することをお勧めします。 それには、「**[!UICONTROL 挿入]**」ボタンをクリックし、追加する設定のタイプを選択します。

   ![挿入メニューを開いた状態でスキーマページを編集し、文字列や整数などの属性タイプを表示します。](assets/create_new_content.png)

1. 契約テーブルの設定を定義します。

   ベストプラクティスとして、`dataSource="nms:extAccount:ffda"` 属性を追加して、Cloud データベースにテーブルを作成します。 この属性は、新しいテーブルを作成する際にデフォルトで追加されます。

   ```xml
   <srcSchema created="YYYY-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" lastModified="YYYY-MM-DD HH:MM:SS.TZ"
           mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

   契約タイプの定義済みリストを追加します。

   ```xml
   <srcSchema created="AA-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png" label="Contracts" labelSingular="Contract" AA-MM-DD HH:MM:SS.TZ"mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <enumeration basetype="byte" name="typeContract">
         <value label="Home" name="home" value="0"/>
         <value label="Car" name="car" value="1"/>
         <value label="Health" name="health" value="2"/>
         <value label="Pension fund" name="pension fund" value="2"/>
      </enumeration>
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

1. スキーマを保存し、「**[!UICONTROL 構造]**」タブをクリックして構造を生成します。

   ![契約スキーマのリスト所有者、共同所有者、契約番号、およびサブスクリプション日付属性の「構造」タブ。](assets/configuration_structure.png)

1. データベース構造を更新して、スキーマのリンク先となるテーブルを作成します。 詳しくは、[&#x200B; データベース構造の更新](update-database-structure.md)を参照してください。
