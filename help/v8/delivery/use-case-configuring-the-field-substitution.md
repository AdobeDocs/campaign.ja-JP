---
product: campaign
title: ユースケース：フィールド置換の設定
description: ユースケース：フィールド置換の設定
feature: Seed Address
version: Campaign v8, Campaign Classic v7
exl-id: 3f567b2d-6f98-4831-af84-7db17fd12c6e
TQID: 'https://experienceleague.adobe.com/IJ-Kie5L-2m-7GDoYregJNglQRPeWsCnXaWjUcDT6TU'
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
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
  - id: f852274f-9e3d-5d58-ae48-3ec2fd81baf0
    internal-label: Seed Address
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '504'
ht-degree: 94%
---
# ユースケース：フィールド置換の設定{#use-case-configuring-the-field-substitution}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;配信の作成時に時間を節約するために、シードアドレスのランダムフィールド置換をデータスキーマを編集してパーソナライゼーションを設定することにより、シードアドレスのランダムフィールド置換を設定する方法を説明します。

>[!ENDSHADEBOX]

ランダムなフィールド置換は、配信時に、シードアドレスの未入力部分に当てはめる値（例えば、名前、市区町村など）を受信者リストから取得して使用する機能です。

この置換機能を使用すると、配信を作成する際、配信のターゲット受信者リストからランダムに取得してシードアドレスに適用できるので、望ましい値をシードアドレスに手動入力する手間が省けます。

## コンテキスト {#context}

このユースケースでは、**My online library** というサイトで、顧客が好きな読み物のジャンルに応じた割引販売の情報を送付するとします。

配信管理者は、好みのジャンルとリンクされたパーソナライゼーションフィールドを顧客のメールと統合しました。 目的は、いくつかのシードアドレスを使用することです。これらのシードアドレスのテーブルにはパーソナライゼーションフィールドがありますが、そこには値が保存されていません。

ランダムなフィールド置換を使用するには、次の条件が揃っている必要があります。

* 1 つまたは複数のパーソナライゼーションフィールドを使用する配信であること
* 配信に使用するパーソナライゼーションフィールドに合わせて&#x200B;**データスキーマ**&#x200B;に変更を加えたシードアドレスがあること

## 配信の作成 {#step-1---creating-a-delivery}

配信の作成手順について詳しくは、[Campaign v8 ドキュメント](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/email.html?lang=ja){target="_blank"}を参照してください。

以下は、配信責任者がニュースレターを作成した例です。

![](assets/dlv_seeds_usecase_24.png)

## シードアドレスのデータスキーマの編集 {#editing-the-seed-addresses-data-schema}

データスキーマの変更方法については、の節で説明しています。

この例では、次のように、受信者のデータスキーマから値を 1 つ取得してシードアドレスのデータスキーマに追加するものとします。

```
 <attribute label="Favorite literary genre" length="80" name="favoriteLiteraryGenre"
               type="string" userEnum="favoriteLiteraryGenre"/>
```

この列挙は、顧客が好む読み物のジャンルを指定するためのものです。

データスキーマに加えたこの変更がシードアドレスの&#x200B;**入力フォーム**&#x200B;に表示されるようにするには、入力フォームを更新する必要があります。 [入力フォームの更新](use-case-selecting-seed-addresses-on-criteria.md#updating-the-input-form)の節を参照してください。

## パーソナライゼーションの設定 {#configuring-personalization}

1. 配信を開きます。

   この例では、配信には 2 つのパーソナライゼーションフィールドがあります（受信者の「**名**」と「**好きな読み物のジャンル**」）。

   ![](assets/dlv_seeds_usecase_25.png)

1. 配信リストとシードアドレスを設定します。 [ターゲット母集団の特定](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/send/create-message){target="_blank"}（キャンペーン v8 ドキュメント）を参照してください。

   この例では、**SF ジャンルを好んで読む**&#x200B;顧客をメインターゲット母集団にします。

   ![](assets/dlv_seeds_usecase_26.png)

   シードアドレスを配信に追加します。

   ![](assets/dlv_seeds_usecase_27.png)

   >[!NOTE]
   >
   >**[!UICONTROL 動的条件を編集...]**&#x200B;リンクについて詳しくは、[ユースケース：条件によるシードアドレスの選択](use-case-selecting-seed-addresses-on-criteria.md)を参照してください。

1. 「**[!UICONTROL プレビュー]**」タブをクリックし、いずれかのシードアドレスを選択して、パーソナライゼーションをテストします。

   ![](assets/dlv_seeds_usecase_28.png)

   パーソナライゼーションフィールドの 1 つが空になっていることがわかります。 このフィールドに入るデータがシードアドレスに含まれていないので、HTML コンテンツプレビュー機能で値が表示されません。

   フィールドのランダムな置換は、**配信時**&#x200B;に実行されます。

1. 「**[!UICONTROL 送信]**」ボタンをクリックします。
1. 配信を分析し、**配信を確定**&#x200B;します。

   シードアドレスに含まれるユーザーの受信ボックスに配信が届きます。

   フィールドのパーソナライゼーションが機能しています。

   ![](assets/dlv_seeds_usecase_08.png)
