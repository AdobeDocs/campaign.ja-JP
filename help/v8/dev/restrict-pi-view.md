---
title: PI の閲覧を制限
description: PI の閲覧を制限する方法を学ぶ
feature: PI, Privacy, Configuration
version: Campaign v8, Campaign Classic v7
role: Developer
level: Intermediate, Experienced
exl-id: 1b833745-71d7-430d-ac7d-c830c78ea232
TQID: 'https://experienceleague.adobe.com/MRPX97V84a4r1eVIIyrU2Z7ZwiNkn-RHMZGQG3YV9ec'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '478'
ht-degree: 70%
---
# PI の閲覧を制限{#restricting-pii-view}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、スキーマフィールドにaccessibleIf属性を適用し、ログテーブルを保護して、マーケティングユーザーから受信者の個人情報を非表示にし、データが不正使用されるのを防ぐ方法を説明します。

>[!ENDSHADEBOX]

## 概要 {#overview}

マーケティングユーザーがデータレコードにアクセスできるようにし、受信者の個人情報（PI）である氏名やメールアドレスなどを表示させたくない場合は、以下のガイドラインを適用してプライバシーを保護し、データが通常のキャンペーンオペレーターによって悪用されるのを防ぎます。

## 実装 {#implementation}

任意の要素または属性に適用できる特定の属性がスキーマに追加され、既存の属性 **[!UICONTROL visibleIf]** を補完します。 この属性は **[!UICONTROL accessibleIf]** です。 現在のユーザーコンテキストに関連する XTK 式を含む場合は、例えば **[!UICONTROL HasNamedRight]** や **[!UICONTROL $(login)]** を利用できます。

この使用法を示す受信者スキーマ拡張のサンプルを以下に示します。

```xml
<srcSchema desc="Recipient table (profiles" entitySchema="xtk:srcSchema" extendedSchema="xxl:nmsRecipientXl"
           img="nms:recipient.png" label="Recipients" labelSingular="Recipient"
           name="recipient" namespace="sec" xtkschema="xtk:srcSchema">
  <element desc="Recipient table (profiles" img="xxl:recipient.png" label="Recipients"
           labelSingular="Recipient" name="recipient">
    <attribute name="firstName" accessibleIf="$(login)=='admin'"/>
    <attribute name="lastName" visibleIf="$(login)=='admin'"/>
    <attribute name="email" accessibleIf="$(login)=='admin'"/>
  </element>
</srcSchema>
```

主なプロパティは次のとおりです。

* **[!UICONTROL visibleIf]**: メタデータからフィールドを非表示にします。したがって、スキーマビュー、列選択、または[式ビルダー](../../v8/start/filter-conditions.md#list-of-functions)内ではフィールドにアクセスできません。 ただし、フィールド名を式に手動で入力した場合は、値が表示され、データは非表示にはなりません。
* **[!UICONTROL accessibleIf]**：結果のクエリからデータを非表示にします（空の値に置き換えます）。 visibleIfが空の場合は、**[!UICONTROL accessibleIf]**&#x200B;と同じ式を取得します。

Campaign でこの属性を使用した場合の結果は次のとおりです。

* コンソールの汎用クエリエディターを使用してデータを表示することはありません。
* 概要リストとレコードリスト（コンソール）にはデータが表示されません。
* 詳細表示では、データは読み取り専用になります。
* データは、フィルター内でのみ使用できます（つまり、二分法を使用して値を推測することは可能です）。
* 制限付きフィールドを使用して作成された式も制限されます。lower（@email）は @email と同様にアクセス可能になります。
* ワークフローでは、制限付きの列をトランジションの追加の列としてターゲット母集団に追加できますが、Adobe Campaign ユーザーはアクセスできません。
* ターゲット母集団をグループ（リスト）に保存する場合、保存されるフィールドの特性はデータのソースと同じです。
* デフォルトでは、JS コードからデータにアクセスできません。

>[!IMPORTANT]
>
>重要なパラメーター（複合キー内のパラメーターなど）に **accessibleIf** 属性を使用すると、非表示のデータにより、データの読み取りが許可されていないユーザーにエラーが発生する場合があります。 これにより、クエリのエラーや予期しない動作が発生する場合があります。 中断を防ぐために、必須のパラメーターに確実にアクセスできるようにします。

## 推奨事項 {#recommendations}

各配信で、電子メールアドレスが **[!UICONTROL broadLog]** テーブルと **[!UICONTROL forecastLog]** テーブルにコピーされます。そのため、これらのフィールドも保護する必要があります。

以下に、これを実装するログテーブル拡張のサンプルを示します。

```xml
<srcSchema entitySchema="xtk:srcSchema" extendedSchema="nms:broadLogRcp" img="nms:broadLog.png"
           label="Recipient delivery logs" labelSingular="Recipient delivery log"
           name="broadLogRcp" namespace="sec" xtkschema="xtk:srcSchema">
  <element img="nms:broadLog.png" label="Recipient delivery logs" labelSingular="Recipient delivery log"
           name="broadLogRcp">
    <attribute accessibleIf="$(login)=='admin'" name="address"/>
  </element>
</srcSchema>
<srcSchema desc="Delivery messages being prepared." entitySchema="xtk:srcSchema"
           extendedSchema="nms:tmpBroadcast" img="" label="Messages being prepared"
           labelSingular="Message" name="tmpBroadcast" namespace="sec" xtkschema="xtk:srcSchema">
  <element desc="Delivery messages being prepared." label="Messages being prepared"
           labelSingular="Message" name="tmpBroadcast">
    <attribute accessibleIf="$(login)=='admin'" name="address"/>
  </element>
</srcSchema>
<srcSchema entitySchema="xtk:srcSchema" extendedSchema="nms:excludeLogRcp" img="nms:excludeLog.png"
           label="Recipient exclusion logs" labelSingular="Recipient exclusion log"
           name="excludeLogRcp" namespace="sec" xtkschema="xtk:srcSchema">
  <element img="nms:excludeLog.png" label="Recipient exclusion logs" labelSingular="Recipient exclusion log"
           name="excludeLogRcp">
    <attribute accessibleIf="$(login)=='admin'" name="address"/>
  </element>
</srcSchema>
```

>[!CAUTION]
>
>この制限は、技術者以外のユーザーにのみ適用され、データを分離しません。関連する権限を持つ技術ユーザーは、データを取得できます。
