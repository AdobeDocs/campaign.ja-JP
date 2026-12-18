---
product: campaign
title: Campaign でのデータスキーマの使用
description: Campaign でのデータスキーマの使用方法を学ぶ
feature: Data Model
version: Campaign v8, Campaign Classic v7
role: User, Developer
exl-id: 3e28bfee-0321-40f4-9ef6-1bdb5b25041b
TQID: 'https://experienceleague.adobe.com/o90zid7-rdTsQVYd-PZZEWFhrBLiK-Yo7KhAHmzv2is'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '611'
ht-degree: 93%
---
# Campaign でのデータスキーマの使用{#data-schemas}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;要素の定義を因数分解して、同じ構造を持つ他の要素で再利用できるように、データ型、プロパティ、コレクション要素、要素参照を使用してコンテンツ管理スキーマを構造化する方法を説明します。

>[!ENDSHADEBOX]

Adobe Campaign のデータスキーマ使用に関する一般的な原理を一部紹介します。

Adobe Campaign でのデータスキーマの作成と設定について詳しくは、[このセクション](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/developer/schemas-forms/schemas){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

## スキーマの構造 {#schema-structure}

データスキーマの XML ドキュメントには、**name** 属性と **namespace** 属性が設定された **`<srcschema>`** ルート要素が必要です。これにより、スキーマの名前と名前空間が指定されます。

```
<srcSchema name="schema_name" namespace="namespace">
...
</srcSchema>
```

スキーマのエントリポイントは、スキーマのメイン要素です。 メイン要素はスキーマと同じ名前なので、識別は容易です。また、メイン要素はルート要素の子でなければなりません。 コンテンツの記述は、この要素から始まります。

コンテンツ管理スキーマでは、メイン要素は次の行で表されます。

```
<element name="book" template="ncm:content" xmlChildren="true">
```

**template** 属性をメイン要素に入力することで、汎用プロパティを持つスキーマを、名前、作成日、作成者、関連付けられた文字列などすべてのコンテンツ定義に拡張できます。

これらのプロパティは、**ncm:content** スキーマに記述されます。

>[!NOTE]
>
>**xmlChildren** 属性が存在する場合、メイン要素に入力するデータ構造がコンテンツインスタンスの XML ドキュメントに保存されるということを意味します。

>[!CAUTION]
>
>新しいスキーマを作成するときや、スキーマ拡張の際には、スキーマ全体で同じプライマリキーシーケンス値（@pkSequence）を維持する必要があります。

## データタイプ {#data-types}

タイプが設定されたコンテンツ管理スキーマの例を次に示します。

```
<srcSchema name="book" namespace="cus">
  <element name="book" template="ncm:content" xmlChildren="true">
    <attribute name="title" type="string"/>
    <attribute name="date" type="date"/>
    <attribute name="language" type="string"/>
    <element name="chapter">
      <attribute name="name" type="string"/>
      <element name="page" type="string>
        <attribute name="number" type="short"/>
      </element>
    </element>
  </element>
</element>
```

## プロパティ {#properties}

様々なプロパティを使用して、データスキーマの **`<element>`** 要素と **`<attribute>`** 要素をエンリッチメントできます。

コンテンツ管理で使用する主なプロパティには次のものがあります。

* **label**：短い説明
* **desc**：長い説明
* **default**：コンテンツ作成のデフォルト値を返す式
* **userEnum**：このフィールドに入力された値を保存および表示するための自由列挙
* **enum**：使用可能な値のリストがあらかじめわかっている場合に使用する固定列挙

プロパティが設定されたスキーマの例を次に示します。

```
<srcSchema name="book" namespace="cus">
  <enumeration name="language" basetype="string" default="eng">    
    <value name="fra" label="French"/>    
    <value name="eng" label="English"/>   
  </enumeration>

  <element name="book" label="Book" desc="Example book" template="ncm:content" xmlChildren="true">
    <attribute name="title" type="string" label="Title" default="'New book'"/>
    <attribute name="date" type="date" default="GetDate()"/>
    <attribute name="language" type="string" label="Language" enum="language"/>
    <element name="chapter" label="Chapter">
      <attribute name="name" type="string" label="Name" desc="Name of chapter"/>
      <element name="page" type="string" label="Page" desc="Page content">
        <attribute name="number" type="short" label="Number" default="CounterValue('numPage')"/>
      </element>
    </element>
  </element>
</srcSchema>
```

## コレクション要素 {#collection-elements}

コレクションは、同じ名前と同じ階層レベルを持つ要素のリストです。

次の例では、**`<chapter>`** 要素と **`<page>`** 要素がコレクション要素です。 したがって、**unbound** 属性をこれらの要素の定義に追加する必要があります。

```
<element name="chapter" label="Chapter" unbound="true" ordered="true">
```

```
<element name="page" type="string" label="Page" desc="Content of page" unbound="true">
```

>[!NOTE]
>
>**ordered=&quot;true&quot;** 属性を指定することによって、挿入されるコレクション要素を並べ替えることができます。

## 要素の参照 {#element-referencing}

コンテンツスキーマでは、要素の参照が多用されます。 これにより、同じ構造を持つ他の要素でも参照できるように、**`<element>`** 要素の定義を分解できます。

参照先要素の **ref** 属性には、参照元要素のパス（XPath）を設定する必要があります。

**例**：サンプルのスキーマの **`<chapter>`** 要素と同じ構造を持つ **Appendix** 節の追加。

```
<srcSchema name="book" namespace="cus">
  <element name="section">
    <attribute name="name" type="string" label="Name" desc="Name"/>
    <element name="page" type="string" label="Page" desc="Content of page">
      <attribute name="number" type="short" label="Number" default="CounterValue('numPage')"/>
    </element>

  <element name="book" label="Book" desc="Example book" template="ncm:content" xmlChildren="true">
    <attribute name="title" type="string" label="Title" default="'New book'"/>
    <attribute name="date" type="date" default="GetDate()"/>
    <attribute name="language" type="string" label="Language" enum="language"/>
    <element name="chapter" label="Chapter" ref="section"/>
    <element name="appendix" label="Appendix" ref="section"/>
  </element>
</srcSchema>
```

chapter の構造は、メイン要素の外側にある「section」という名前の要素に移されます。 chapter と section は、「section」要素を参照します。

## 文字列を計算 {#compute-string}

**計算文字列**&#x200B;は、コンテンツインスタンスを表す文字列を構成するのに使用する XPath 式です。

**計算文字列**&#x200B;が設定されたスキーマの例を次に示します。

```
<srcSchema name="book" namespace="cus">
  <element name="book" label="Book" desc="Example book" template="ncm:content" xmlChildren="true">
    <compute-string expr="@name"/>
    ...
  </element>
</srcSchema>
```

## スキーマの編集 {#editing-schemas}

編集フィールドを使用して、ソーススキーマの XML コンテンツを入力できます。

![](assets/d_ncs_integration_schema_edition.png)

ソーススキーマを保存すると、拡張スキーマ生成が自動的に開始されます。

>[!NOTE]
>
>「**名前**」編集コントロールを使用して、名前と名前空間で構成されるスキーマのキーを入力できます。 スキーマのルート要素の **name** 属性と **namespace** 属性が、スキーマの XML 編集フィールドで自動的に更新されます。
