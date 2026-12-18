---
product: campaign
title: 顔文字リストのカスタマイズ
description: Adobe Campaign を使用するときに顔文字リストをカスタマイズする方法を説明します。
feature: Email, Push
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 8a714eef-ea72-48f3-86d9-5a98b8ddcc6f
TQID: 'https://experienceleague.adobe.com/sCGiJu4peYEbt4i-NnuvOpfQp0WkG-iho-xz-4HNuvg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 75%
---
# 顔文字リストのカスタマイズ {#customize-emoticons}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;新しい絵文字を絵文字リストの列挙に追加し、その表示順序を選択して、配信の「絵文字を挿入」ウィンドウで追加の絵文字を使用できるようにする方法を説明します。

>[!ENDSHADEBOX]

ポップアップに表示される顔文字リストは、リストに値を表示して、特定のフィールドに対するユーザーの選択肢を制限できる列挙によって決まります。
顔文字のリスト順序はカスタマイズでき、リストに他の顔文字を追加することもできます。

顔文字は、メールとプッシュでのみ使用できます。 詳しくは、この[節](defining-the-email-content.md#inserting-emoticons)を参照してください。


## 新しい顔文字の追加 {#add-new-emoticon}

>[!CAUTION]
>
>絵文字リストには81個を超える項目を表示することはできません。

1. この[ページ](https://unicode.org/emoji/charts/full-emoji-list.html)から、追加する新しい顔文字を選択します。 ブラウザーや OS など、様々なプラットフォームと互換性がある必要があります。

1. **[!UICONTROL エクスプローラー]**&#x200B;から、**[!UICONTROL 管理]**／**[!UICONTROL プラットフォーム]**／**[!UICONTROL 列挙]**&#x200B;の順に選択し、**[!UICONTROL 顔文字リスト]**&#x200B;の標準の列挙をクリックします。

   >[!NOTE]
   >
   >標準の列挙は、Adobe Campaign Classic コンソールの管理者のみが管理できます。

   ![管理、プラットフォーム、および列挙を選択したエクスプローラーと、絵文字リストの列挙が強調表示されています](assets/emoticon_1.png)

1. 「**[!UICONTROL 追加]**」をクリックします。

1. 次のフィールドを入力します。

   * **[!UICONTROL U+]**：新しい顔文字のコード。 この[ページ](https://unicode.org/emoji/charts/full-emoji-list.html)には、顔文字のコードのリストがあります。
     互換性の問題を回避するために、ブラウザとすべてのオペレーティングシステムでサポートされている顔文字を選択することをお勧めします。

   * **[!UICONTROL ラベル]**：新しい顔文字のラベル。

   ![新しい絵文字のU+ コードとラベル フィールドを含む列挙値ダイアログ &#x200B;](assets/emoticon_5.png)

1. 設定が完了したら、「**[!UICONTROL OK]**」をクリックし、「**[!UICONTROL 保存]**」をクリックします。
新しい顔文字が自動的にストアに配置されます。

1. 配信の&#x200B;**[!UICONTROL 顔文字を挿入]**&#x200B;ウィンドウに表示するには、新しく作成した顔文字をダブルクリックして選択します。

1. 新しい顔文字を表示する順序を「**[!UICONTROL 表示順]**」ドロップダウンで選択します。 割り当て済みの表示順を選択すると、既存の顔文字が自動的にストアに移動されます。

   <br>この例では、表示順番 61 を選択します。つまり、既にこの順序が設定されているエントリは自動的にストアに移動され、列挙リストで新しいエントリに置き換えられます。

   ![U+ コード、ラベル、表示順序フィールドが61](assets/emoticon_2.png)に設定された列挙値ダイアログ

1. これで、新しい顔文字が&#x200B;**[!UICONTROL 顔文字を挿入リスト]**（標準の列挙）に追加されました。 **[!UICONTROL 表示順]**&#x200B;はいつでも変更できます。また、不要になった顔文字はストアに移動できます。

1. 変更を有効にするには、Adobe Campaign Classic から切断してから再接続します。 新しい顔文字が&#x200B;**[!UICONTROL 顔文字を挿入]**&#x200B;ポップアップウィンドウに表示されない場合は、キャッシュをクリアする必要がある可能性があります。 それには、**[!UICONTROL ファイル／ローカルキャッシュをクリア]**&#x200B;メニューを使用します。

1. 新しい顔文字は、前の手順で設定したように、配信の&#x200B;**[!UICONTROL 顔文字を挿入]**&#x200B;ポップアップウィンドウの 61 番目の位置で確認できます。 配信で絵文字を使用する方法について詳しくは、この[&#x200B; セクション &#x200B;](defining-the-email-content.md#inserting-emoticons)を参照してください。

   ![最後の位置に新しい絵文字を追加した絵文字ポップアップウィンドウを挿入](assets/emoticon_4.png)

1. 次の顔文字が&#x200B;**[!UICONTROL 顔文字を挿入]**&#x200B;ポップアップウィンドウに表示される場合は、設定が正しくありません。 **[!UICONTROL 顔文字リスト]**&#x200B;で、**[!UICONTROL U+]** コードまたは&#x200B;**[!UICONTROL 表示順]**&#x200B;が正しいかどうかを確認します。

   ![誤って設定された顔文字を示す2つの赤い十字アイコンを含む顔文字ポップアップウィンドウを挿入](assets/emoticon_6.png)
