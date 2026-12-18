---
product: campaign
title: ユースケース：基準に基づいたシードアドレスの選択
description: ユースケース：基準に基づいたシードアドレスの選択
feature: Seed Address
version: Campaign v8, Campaign Classic v7
exl-id: 091648b8-bf2d-4595-8be3-287f1ac48edd
TQID: 'https://experienceleague.adobe.com/vVOd7BFN-EgiwiYk-ssMDkkmcUnRyI62tpMk2R-FVAQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
  - id: f852274f-9e3d-5d58-ae48-3ec2fd81baf0
    internal-label: Seed Address
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '976'
ht-degree: 96%
---
# ユースケース：基準に基づいたシードアドレスの選択{#use-case-selecting-seed-addresses-on-criteria}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、シードアドレスデータスキーマを拡張し、入力フォームを更新し、動的条件を定義して、条件に基づいてシードアドレスを選択し、アドレスの設定と更新にかかる時間を節約する方法を説明します。

>[!ENDSHADEBOX]

配信またはキャンペーンのフレームワーク内で、「**[!UICONTROL 動的条件を編集]**」リンクをクリックすると、特定の選択条件に基づいてシードアドレスを指定できます。

この使用例では、**My online library** というサイトが、顧客の読み物の好みに応じてニュースレターのコンテンツをパーソナライズするとします。

配信責任者は、警察を題材とする小説を購入した会員向けのニュースレターを、購買部門と共同で作成しました。

共同作業の最終結果を共有するために、配信管理者はシードアドレスとして購買部門のメンバーを配信先に追加することにしました。 このような場合、動的条件を使用すると、アドレスの設定や更新作業の手間を省くことができます。

動的条件を使用するには、次の条件が揃っている必要があります。

* 配信の送信準備ができていること。
* 使用するシードアドレスが、共通の値を持っていること。 その値は、Adobe Campaign にあらかじめ存在するフィールドの値でかまいません。 この例では、すべてのシードアドレスの「部門」フィールドに「購買」という値が含まれるものとします。これは、Adobe Campaign にデフォルトで用意されているフィールドではありません。

## 手順 1 - 配信の作成 {#step-1---creating-a-delivery}

配信の作成手順について詳しくは、[Campaign v8 ドキュメント](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/email.html?lang=ja){target="_blank"}を参照してください。

この例では、配信責任者がニュースレターを作成し、受信者を選択します。

![](assets/dlv_seeds_usecase_01.png)

## 手順 2 - 共通値の作成 {#step-2---creating-a-common-value}

この例（購買部門）のような共通の値を作成するには、最初にシードアドレスの&#x200B;**データスキーマ**&#x200B;を拡張し、関連する入力フォームを編集する必要があります。

### データスキーマの拡張 {#extending-the-data-schema}

スキーマの拡張について詳しくは、[この節](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/developer/schemas-forms/extend-schema){target="_blank"}（Campaign v8 ドキュメント）を参照してください。

1. **[!UICONTROL 管理／設定／データスキーマ]**&#x200B;ノードで、**[!UICONTROL 新規]**&#x200B;アイコンをクリックします。
1. **[!UICONTROL データスキーマの作成]**&#x200B;ウィンドウで、「**[!UICONTROL スキーマの拡張]**」オプションを選択し、「**[!UICONTROL 次へ]**」をクリックします。

   ![](assets/dlv_seeds_usecase_09.png)

1. 「**[!UICONTROL シードアドレス]**」ソーススキーマを選択し、「**[!UICONTROL 名前空間]**」に「**doc**」と入力して、「**[!UICONTROL OK]**」をクリックします。

   ![](assets/dlv_seeds_usecase_10.png)

1. 「**[!UICONTROL 保存]**」をクリックします。
1. 次に示すコードをコピーし、スキーマ編集ウィンドウで、下のスクリーンショットの場所に貼り付けます。

   ```
     <element name="common">
       <element label="Recipient" name="custom_nms_recipient">
         <attribute label="Department" length="80" name="workField" template="nms:recipient:recipient/@company"
                    type="string" userEnum="workField"/>
       </element>
     </element>
   ```

   ![](assets/dlv_seeds_usecase_20.png)

   さらに、次のコードをコピーし、「**[!UICONTROL エクスポートファイルに挿入するシード]**」の要素の下に貼り付けます。

   ```
       <element aggregate="doc:seedMember:common">
     </element>
   ```

   ![](assets/dlv_seeds_usecase_29.png)

   これは、シードアドレステーブル内に「**[!UICONTROL 部門]**」という新しい列挙を作成したことと、その列挙が標準の **[!UICONTROL @company]** 列挙テンプレート（シードアドレスフォーム内の「**会社**」という名前の下にラベルがあります）に基づくものであることを示すための変更です。

1. 「**[!UICONTROL 保存]**」をクリックします。
1. **[!UICONTROL ツール／詳細設定]**&#x200B;メニューで、「**[!UICONTROL データベース構造を更新]**」オプションを選択します。

   ![](assets/dlv_seeds_usecase_12.png)

1. 更新アシスタントが表示されたら、「**[!UICONTROL 次へ]**」ボタンをクリックし、テーブルを編集ウィンドウにアクセスします。シードアドレスのデータスキーマに加えた変更に合わせて、構造を更新する必要があります。

   ![](assets/dlv_seeds_usecase_13.png)

1. アシスタントの指示に従って、更新を実行するページが表示されるまで操作を進めます。 「**[!UICONTROL 開始]**」ボタンをクリックします。

   ![](assets/dlv_seeds_usecase_14.png)

   更新が完了したら、アシスタントを閉じます。

1. Adobe Campaign との接続を一旦切断し、再接続します。 これで、シードアドレスのデータスキーマに加えた変更が有効になります。 ただし、変更をシードアドレス画面の表示にも反映させるには、スキーマに対応する&#x200B;**[!UICONTROL 入力フォーム]**&#x200B;を更新する必要があります。 [入力フォームの更新](#updating-the-input-form)の節を参照してください。

#### リンクされたテーブルからのデータスキーマの拡張 {#extending-the-data-schema-from-a-linked-table}

シードアドレスのデータスキーマでは、受信者データスキーマ「受信者」（nms）にリンクされたテーブル内の値を使用できます。

例えば、受信者スキーマにリンクされている「**[!UICONTROL 国]**」テーブル内の「**[!UICONTROL インターネット拡張]**」を統合する必要があるとします。

![](assets/dlv_seeds_usecase_06.png)

その場合、の節で説明されている方法で、シードアドレスのデータスキーマを拡張する必要があります。 ただし、**手順 4** では次のコードを組み込みます。

```
<element name="country">
      <attribute label="Internet Extension" length="2" name="iana" type="string"/>
      <attribute label="Country ISO" length="2" name="countryIsoA2" type="string"/>
    </element>
```

![](assets/dlv_seeds_usecase_11.png)

この記述は次のことを示しています。

* 「**[!UICONTROL インターネット拡張]**」という新しい要素を作成しようとしている
* この要素は「**[!UICONTROL 国]**」テーブルから取得される

>[!CAUTION]
>
>リンクされたテーブル名には、そのリンク先テーブルの **xpath-dst** を指定する必要があります。
>
>これは受信者テーブルの「**[!UICONTROL 国]**」要素に含まれています。

![](assets/dlv_seeds_usecase_07.png)

次に、**手順 5** に従ってシードアドレスの&#x200B;**[!UICONTROL 入力フォーム]**&#x200B;を更新します。

[入力フォームの更新](#updating-the-input-form)の節を参照してください。

#### 入力フォームの更新 {#updating-the-input-form}

1. **[!UICONTROL 管理／設定／入力フォーム]**&#x200B;ノードで、シードアドレスの入力フォームを見つけます。

   ![](assets/dlv_seeds_usecase_19.png)

1. フォームを編集し、「**[!UICONTROL 受信者]**」コンテナ内に次の行を挿入します。

   ```
   <input xpath="@workField"/>
   ```

   ![](assets/dlv_seeds_usecase_21.png)

1. 変更内容を保存します。
1. いずれかのシードアドレスを開きます。 「**[!UICONTROL 受信者]**」テーブル内に、「**[!UICONTROL 部門]**」フィールドが表示されます。

   ![](assets/dlv_seeds_usecase_22.png)

1. 配信に使用するシードアドレスを編集し、「**[!UICONTROL 部門]**」フィールドの値として「**購買**」を入力します。

## 手順 3 - 条件の定義 {#step-3---defining-the-condition}

配信のシードアドレスに動的条件を指定できます。 手順は次のとおりです。

1. 配信を開きます。

   ![](assets/dlv_seeds_usecase_01.png)

1. 「**[!UICONTROL 宛先]**」リンク、「**[!UICONTROL シードアドレス]**」タブの順にクリックし、「**[!UICONTROL 動的条件を編集]**」リンクにアクセスします。

   ![](assets/dlv_seeds_usecase_02.png)

1. 目的に合ったシードアドレスを抽出するための式を選択します。 この例では、「**[!UICONTROL 部門（@workField）]**」式を選択します。

   ![](assets/dlv_seeds_usecase_03.png)

1. 使用する値を選択します。 この例の場合は、ドロップダウンリストから「**購買**」という部門名を選択します。

   ![](assets/dlv_seeds_usecase_17.png)

   >[!NOTE]
   >
   >先ほど作成したスキーマ拡張は&#x200B;**受信者**&#x200B;スキーマに基づいており、 上図の画面に表示されている値は、**受信者**&#x200B;スキーマの列挙値に基づくものです。

1. 「**[!UICONTROL OK]**」をクリックします。

   **[!UICONTROL ターゲットを選択]**&#x200B;ウィンドウにクエリが表示されます。

   ![](assets/dlv_seeds_usecase_04.png)

1. 「**[!UICONTROL OK]**」をクリックして、クエリを承認します。
1. 配信を分析し、「**[!UICONTROL 配信]**」タブをクリックして配信ログを表示します。

   購買部門のシードアドレスは、受信者や他のシードアドレスと同じように、配信保留として表示されます。

   ![](assets/dlv_seeds_usecase_05.png)

1. 「**[!UICONTROL 送信]**」ボタンをクリックして配信を開始します。

   購買部門のメンバーはこの配信のシードアドレスに含まれているので、購買部門の各メンバーのメール受信ボックスにも配信が届きます。

   ![](assets/dlv_seeds_usecase_18.png)
