---
product: campaign
title: パーソナライズされた PDF ドキュメントの生成
description: パーソナライズされた PDF ドキュメントを生成する方法を学ぶ
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f4a329e3-70d2-43cd-a04a-0bbd5e3ca390
TQID: 'https://experienceleague.adobe.com/qfSKBHeQUkAYJb-PSeTxYMxGp-WicmITitT9qh8tHBs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '590'
ht-degree: 87%
---
# パーソナライズされた PDF ドキュメントの生成{#generating-personalized-pdf-documents}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;電子メールの添付ファイル用にPDF ドキュメントを作成する方法、動的テーブルを作成する方法、および外部画像を挿入する方法を説明します。これにより、電子メールのパーソナライゼーションと同じJavaScript機能を持つドキュメントをパーソナライズできます。

>[!ENDSHADEBOX]

## 様々な PDF ドキュメントについて {#about-variable-pdf-documents}

Adobe Campaign では、LibreOffice や Microsoft Word ドキュメントから、メールの添付ファイル用に可変 PDF ドキュメントを生成することができます。

サポートされる拡張子は、「.docx」、「.doc」および「.odt」です。

ドキュメントをパーソナライズする場合、メールのパーソナライゼーションと同じ JavaScript 機能を使用します。

「**[!UICONTROL メッセージの配信中にファイルのコンテンツはパーソナライズされて PDF に変換]**」オプションを有効化する必要があります。 このオプションは、配信メールにファイルを添付する際にアクセスできます。 計算ファイルの添付について詳しくは、[Campaign v8 ドキュメント &#x200B;](attaching-files.md)を参照してください。

動的テーブルを生成する場合や URL 経由で画像を含める場合は、特定のプロセスを実行する必要があります。

## 動的テーブルの生成 {#generating-dynamic-tables}

動的テーブルを生成する手順は次のとおりです。

* 3 つの行と必要な数の列を含むテーブルを作成し、レイアウト（境界線など）を設定します。
* テーブルにカーソルを置いて、**[!UICONTROL 表／表プロパティ]**&#x200B;メニューをクリックします。 「**[!UICONTROL 表]**」タブに移動して、**NlJsTable** で始まる名前を入力します。
* 1 行目の最初のセルで、テーブルで表示する値の反復処理を可能にするループ（例：for）を定義します。
* テーブルの 2 行目の各セルに、表示する値を返すスクリプトを挿入します。
* テーブルの 3 行目（最後の行）でループを閉じます。

## 外部画像の挿入 {#inserting-external-images}

>[!IMPORTANT]
>
>リリース 8.9.3には、外部URL 許可リストの更新が含まれています。 リソースが中断することなく継続して読み込まれるよう、添付ファイルの外部画像で使用されるドメインが、インスタンスの承認済み許可リストに追加されていることを確認してください。 Campaign 管理者として、コントロールパネルを使用して、許可リスト登録済み URL を追加および管理してください。 手順について詳しくは、[URL 権限の追加](https://experienceleague.adobe.com/ja/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}を参照してください。

外部画像の挿入は、例えば、画像付きドキュメントの URL が受信者のフィールドに入力されており、そのドキュメントをパーソナライズしたい場合に便利です。

そのためには、パーソナライゼーションブロックを設定してから、パーソナライゼーションブロックに対する呼び出しを添付ファイルに含める必要があります。

**例：受信者の国に応じてパーソナライズされたロゴを挿入する**

**ステップ 1：添付ファイルの作成：**

* パーソナライゼーションブロックに対する呼び出し **&lt;%@ include view=&quot;blockname&quot; %>** を挿入します。
* コンテンツ（パーソナライズされている、またはパーソナライズされていない）をファイルの本文に挿入します。

**ステップ 2：パーソナライゼーションブロックの作成：**

* Adobe Campaign コンソールの&#x200B;**[!UICONTROL リソース／キャンペーン管理／パーソナライゼーションブロック]**&#x200B;メニューに移動します。
* 「My_Logo」を内部名に持つ新しい「My Logo」パーソナライゼーションブロックを作成します。
* 「**[!UICONTROL 詳細設定...]**」リンクをクリックして、「**[!UICONTROL ブロックは次に含まれるオプションで「添付ファイル」をオンにします]**」オプションをオンにします。 これにより、パーソナライゼーションブロックの定義を直接 OpenOffice ファイルのコンテンツにコピーできます。

  ![&#x200B; コンテンツタイプとエディター内のOpenOffice XML定義を含むMy Logo パーソナライゼーションブロック &#x200B;](assets/s_ncs_pdf_bloc_option.png)

  パーソナライゼーションブロック内の 2 つのタイプの宣言を区別する必要があります。

  * パーソナライゼーションフィールドの Adobe Campaign コードにおける「開く」および「閉じる」山括弧は、エスケープ文字（それぞれ `&lt;` と `&gt;`）で置き換える必要があります。
  * OpenOffice XML コード全体が OpenOffice ドキュメントにコピーされます。

今回の例では、パーソナライゼーションブロックは次のようになります。

```html
<% if (recipient.country.label == "Germany") { %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_germany.png />
</draw:frame>
<% } else
if (recipient.country.label == "USA")
{ %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_USA.png />
</draw:frame>
<% } %>
```

受信者の国に応じて、パーソナライズされたコンテンツが配信にリンクされているドキュメントに表示されます。
