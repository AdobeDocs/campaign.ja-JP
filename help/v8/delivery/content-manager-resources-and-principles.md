---
product: campaign
title: コンテンツマネージャーのリソースと原則
description: コンテンツマネージャーのリソースと原則
feature: Templates
version: Campaign v8, Campaign Classic v7
role: User, Developer
exl-id: ade3f1d1-2235-4148-9b6f-721d3f521a15
TQID: 'https://experienceleague.adobe.com/xWBOrnm4v7N3XOVvOcPNqngz0cDvvT39tI3xJVKdFZg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: baf8e746-117b-5e73-b179-0a83edc0295f
    internal-label: Templates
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: ce44533e-8ec8-4e11-a9e9-78b0fe561832
    internal-label: Content structure
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '277'
ht-degree: 85%
---
# コンテンツマネージャーのリソースと原則{#content-manager-resources-and-principles}

>[!BEGINSHADEBOX]

**このページ：** XML ドキュメントで構造化されたコンテンツ ブロックが、XSLまたはJavaScript テンプレート スタイルシートと組み合わされる仕組み、および必要なリソースについて説明します。これにより、HTMLおよびテキスト形式で公開テンプレート出力を生成できます。

>[!ENDSHADEBOX]

パブリッシュテンプレートを定義する必要があります。このテンプレートには、コンテンツごとの変換テンプレートが含まれます。

コンテンツブロックは、データストレージ用の XML ドキュメント内で構造化します。 編集インターフェイスを使用して、Adobe Campaign のクライアントコンソールまたは Web ブラウザーからコンテンツを入力します。 コンテンツは、XML フローのキャプチャまたはデータベースに集計されたデータから自動的に入力することもできます。

XML ドキュメントと XSL スタイルシートまたは JavaScript テンプレートのスタイルシートを組み合わせると、様々なフォーマット（HTML、テキスト）のパブリッシュテンプレートモデルが自動的に生成されます。

![](assets/d_ncs_content_process.png)

コンテンツの設定には次のリソースが必要です。

* データスキーマ：XML コンテンツ構造を記述したもの。 詳しくは、[データスキーマ](data-schemas.md)を参照してください。
* データ入力フォーム：データ入力画面の構造。 詳しくは、[入力フォーム](input-forms.md)を参照してください。
* 画像：データ入力フォームで使用する画像。 詳しくは、[画像の管理](formatting.md#image-management)を参照してください。
* スタイルシート：XSLT 言語を使用した出力ドキュメントの書式設定。 詳しくは、[フォーマット設定](formatting.md)を参照してください。
* JavaScript テンプレート：JavaScript 言語を使用した出力ドキュメントの書式設定。 詳しくは、[パブリッシュテンプレート](publication-templates.md)を参照してください。
* JavaScript コード：データ集計用の JavaScript コード。 詳しくは、[集約](publication-templates.md#aggregator)を参照してください。
* パブリッシュテンプレート：パブリッシュテンプレートの定義。 詳しくは、[パブリッシュテンプレート](publication-templates.md)を参照してください。
* コンテンツ：作成してパブリッシュするコンテンツインスタンス。 詳しくは、[コンテンツテンプレートの使用](using-a-content-template.md)を参照してください。
