---
product: campaign
title: ワークフローによる自動化
description: ワークフローを使用してコンテンツ管理を自動化する方法を学ぶ
feature: Workflows
version: Campaign v8, Campaign Classic v7
role: User
exl-id: bc6ebf5d-cc21-4750-9713-2bf259e7d6bf
TQID: 'https://experienceleague.adobe.com/1SOn2SJRorjHHnLSjPM16K5lFSkRcWvm9wpiEI7WsQk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '883'
ht-degree: 95%
---
# ワークフローを使用した自動化{#automating-via-workflows}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、コンテンツの作成と配信を自動化する方法、後で公開するコンテンツを作成する方法、ワークフローを使用して配信とそのコンテンツを作成する方法を説明します。これにより、ターゲットのクエリとコンテンツの更新が完了したら、配信を開始できます。

>[!ENDSHADEBOX]

コンテンツ管理コンテンツの作成、編集、パブリッシングは、ワークフローを使用して自動化できます。

## 例 {#examples}

### コンテンツの作成と配信の自動化 {#automating-content-creation-and-delivery}

次の例では、コンテンツブロックの作成および配信を自動化します。

![](assets/d_ncs_content_workflow2.png)

コンテンツは、「コンテンツ管理」アクティビティを使用して設定します。

![](assets/d_ncs_content_workflow3.png)

新しいコンテンツインスタンスは、パブリッシュモデルとコンテンツ文字列のフォルダーを使用して作成されます。

この例では、配信の件名がオーバーロードされています。 この件名が、**[!UICONTROL 配信]**&#x200B;テンプレートに入力された件名の代わりに使用されるようになります。

コンテンツは、入力された URL から呼び出される XML フィードで自動的に設定されます。

```
<?xml version='1.0' encoding='ISO-8859-1'?>
<book name="Content automation test" date="2008/06/08" language="eng" computeString="Content automation test">
  <section id="1" name="Introduction">
    <page>Introduction to input forms.</page>
  </section>
</book>
```

データフォーマットがパブリッシュテンプレート（この例では **cus:book**）に入力したデータスキーマと一致していないので、**`<section>`** 要素を **`<chapter>`** 要素で置き換える必要があります。 「cus:book-workflow.xsl」スタイルシートを適用して、必要な変更を行う必要があります。

使用する XSLT スタイルシートのソースコード：

```
<?xml version="1.0" encoding="utf-8"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
 <xsl:output indent="yes" method="xml"  encoding="ISO-8859-1"/>

 <xsl:template match="text()|@*"/>

  <xsl:template match="*">
    <xsl:variable name="element.name" select="name(.)"/>
    <xsl:element name="{$element.name}">
      <xsl:copy-of select="text()|@*"/>
      <xsl:apply-templates/>
    </xsl:element>
  </xsl:template>

  <xsl:template match="book">
  <book name="test">
     <xsl:apply-templates/>
    <book>
 </xsl:template>

  <xsl:template match="section">
    <chapter>
      <xsl:for-each select="@*">
        <xsl:copy-of select="."/>
      </xsl:for-each>
       <xsl:apply-templates/>
    </chapter>
  </xsl:template>
  
</xsl:stylesheet>
```

アクティビティの最後のアクションは、コンテンツインスタンスを保存して、次のタスクに進むことです。

ターゲティングは、**クエリ**&#x200B;アクティビティによって実行されます。

ターゲットのクエリとコンテンツの更新が完了した場合にのみ配信を開始するように、**AND 結合**&#x200B;アクティビティが追加されています。

配信アクションは、**配信**&#x200B;アクティビティを使用して設定します。

![](assets/d_ncs_content_workflow4.png)

テンプレートをベースとして、新しい配信アクションが作成されます。

アクティビティの配信テンプレートを使用して、パブリッシュテンプレートの変換テンプレートを選択します。 コンテンツ生成では、配信テンプレートを持たない、またはアクティビティと同じテンプレートを使用して参照される、すべての HTML テンプレートおよびテキストテンプレートが対象とするようになります。

配信するターゲットは、受信イベントを使用して入力します。

配信コンテンツは、受信イベントを使用して入力します。

アクティビティの最後のアクションは、配信を準備し、開始することです。

### 後で公開するコンテンツの作成 {#creating-content-and-publishing-it-later}

この例では、コンテンツブロックを作成し、特定の時間が経過した後にファイルのパブリッシュを開始します。

![](assets/d_ncs_content_workflow5.png)

最初の&#x200B;**コンテンツ管理**&#x200B;タスクがコンテンツインスタンスを作成します。

![](assets/d_ncs_content_workflow6.png)

>[!NOTE]
>
>変換テンプレートウィンドウの「**[!UICONTROL パブリッシュ]**」タブに、生成するターゲットのロケーションを設定する必要があります。

次のトランジションを 1 週間一時停止するために、待機アクティビティを追加します。

![](assets/d_ncs_content_workflow7.png)

この期間中にコンテンツを手動で入力します。

次のタスクがコンテンツ生成を開始します。

![](assets/d_ncs_content_workflow8.png)

パブリッシュするコンテンツは、受信イベントを使用して入力します。

最後のアクションは、パブリッシュディレクトリを指定して、このコンテンツを生成することです。

**JavaScript コード**&#x200B;アクティビティが、生成された各ファイルの完全な名前を取得します。

![](assets/d_ncs_content_workflow9.png)

### 配信とそのコンテンツの作成 {#creating-the-delivery-and-its-content}

この例も最初の例と同じ考え方です。最初の手順では、配信アクションを作成するだけです。

![](assets/d_ncs_content_workflow10.png)

最初の&#x200B;**配信を作成**&#x200B;タスクが配信アクションを作成します。

分岐アクティビティを使用して、ターゲットの計算とコンテンツインスタンスの作成を同時に開始できます。

タスクを実行すると、AND 結合ボックスが&#x200B;**配信**&#x200B;タスクを有効化して、以前作成したコンテンツとターゲティングで配信を開始します。

![](assets/d_ncs_content_workflow11.png)

開始する配信アクションは、トランジションを使用して入力します。

配信するターゲットは、受信イベントを使用して入力します。

配信コンテンツは、受信イベントを使用して入力します。

アクティビティの最後のアクションは、配信を準備し、開始することです。

### Amazon Simple Storage Service（S3）コネクタからのコンテンツのインポート {#importing-content-from-amazon-simple-storage-service--s3--connector}

配信コンテンツが Amazon Simple Storage Service（S3）バケットにある場合、このコンテンツを Adobe Campaign 配信に容易に読み込むことができます。 [Campaign v8 ドキュメント](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html?lang=ja){target="_blank"}を参照してください。


## 半自動更新 {#semi-automatic-update}

コンテンツデータは、「半自動」モードで更新できます。 このデータは、URL を介して XML フィードから復元できます。

データ復元の有効化は、入力フォームから手動で実行します。

その目的は、フォーム内に **editBtn** タイプの **`<input>`** フィールドを宣言することです。 このコントロールは、編集領域と、処理を開始するためのボタンで構成されます。

編集領域では、取得するデータの XML フィードの URL を生成するために使用する可変データを入力できます。

ボタンは、**`<input>`** タグの下に入力された **GetAndTransform** SOAP メソッドを実行します。

フォーム内のコントロールの宣言は、次のようになります。

```
<input type="editbtn" xpath="<path>">
  <enter>
    <soapCall name="GetAndTransform" service="ncm:content">
      <param exprIn="<url>" type="string"/>
      <param exprIn="'xtk:xslt|<style sheet>'" type="string"/>
      <param type="DOMElement" xpathOut="<output path>"/>
    </soapCall>
  </enter>
</input>
```

**GetAndTransform** メソッドは、**`<input>`** タグの **`<enter>`** 要素の下で宣言する必要があります。 このタグは、動的に生成される式から、XML データを復元する URL をパラメーターとして取得します。 この関数の 2 番目のパラメーター設定は任意で、取得した XML データがコンテンツと同じフォーマットではない場合に、中間変換で使用されるスタイルシートを参照します。

出力では、最後のパラメーターに入力されたパスをベースとして、コンテンツを更新します。

**例**：この例を、「cus:book」スキーマを使用して説明します。

半自動更新編集コントロールの入力フォームを追加します。

![](assets/d_ncs_content_exemple9.png)

```
<input label="File name" type="editbtn" xpath="/tmp/@name">
  <enter>
    <soapCall name="GetAndTransform" service="ncm:content">
      <param exprIn="'https://myserver.adobe.com/incoming/' + [/tmp/@name] + '.xml'" type="string"/>
      <param exprIn="'xtk:xslt|cus:book-workflow.xsl'" type="string"/>
      <param type="DOMElement" xpathOut="."/>
    </soapCall>
  </enter>
</input>
```

編集領域で、取得するファイルの名前を入力できます。 URL は、この名前に基づいて生成されます（例：https://myserver.adobe.com/incomin/data.xml）

取得するデータのフォーマットは、ワークフローの自動化の例 1 と同じです。 この例の「cus:book-workflow.xsl」スタイルシートを使用する必要があります。

ジョブの実行結果によって、パス「.」からコンテンツインスタンスが更新されます。
