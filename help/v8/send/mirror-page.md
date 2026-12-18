---
title: ミラーページへのリンクの追加
description: ミラーページへのリンクを追加および管理する方法を学ぶ
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 7bf3937c-484d-4404-8a9b-de7a10f5455a
TQID: 'https://experienceleague.adobe.com/IhK-z4Uj1G3O90YyCAlqdy39qACE6jcMvpjv875OhLc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '558'
ht-degree: 76%
---
# ミラーページへのリンク {#mirror-page}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、ミラーページへのリンクを追加し、生成を管理し、受信者を確認して、ユーザーが受信箱でレンダリングの問題や壊れた画像を経験した場合にメールをオンラインで表示できるようにする方法を説明します。

>[!ENDSHADEBOX]

## ミラーページについて {#about-mirror-page}

ミラーページは、メールのオンラインバージョンです。

ほとんどのメールクライアントは問題なく画像をレンダリングしますが、一部のプリセットではセキュリティ上の理由から画像を表示できない場合があります。 ユーザーは、インボックスで表示しようとした際にレンダリングの問題や壊れた画像が発生した場合などに、メールのミラーページを参照できます。 アクセシビリティ上の理由から、またはソーシャル共有を促進するために、オンラインバージョンを提供することもお勧めします。

Adobe Campaign で生成されるミラーページには、すべてのパーソナライゼーションデータが含まれています。

![ミラーリンクのサンプル](assets/mirror-page-link.png){width="600"}

## ミラーページへのリンクの追加 {#link-to-mirror-page}

ミラーページへのリンクを挿入することをお勧めします。 このリンクには、「このメールをブラウザーに表示」や「これをオンラインで読む」などがあります。 多くの場合、メールのヘッダーやフッターに配置されています。

Adobe Campaign では、専用の&#x200B;**パーソナライゼーションブロック**&#x200B;を使用して、メールのコンテンツにミラーページへのリンクを挿入できます。 ビルトインの「**ミラーページへのリンク**」パーソナライゼーションブロックでは、`<%@ include view='MirrorPage' %>` コードをメールのコンテンツに挿入します。

![追加してミラーページへのリンクを選択したメールエディターのパーソナライゼーションメニュー](assets/mirror-page-insert.png){width="800"}


パーソナライゼーションコンテンツブロックの挿入について詳しくは、[パーソナライゼーションブロック](personalization-blocks.md)を参照してください。

## ミラーページの生成を管理 {#mirror-page-generation}

メールコンテンツが空でない場合や、ミラーページへのリンク（別名ミラーリンク）が含まれている場合、デフォルトでは、Adobe Campaign がミラーページを自動的に生成します。

メールのミラーページの生成モードを制御できます。 オプションは配信プロパティで選択できます。 これらのオプションにアクセスするには：

1. メールプロパティの「**[!UICONTROL 有効性]**」タブを参照します。
1. 「**ミラーページの管理**」セクションで、「**[!UICONTROL モード]**」ドロップダウンリストを確認します。

![&#x200B; ミラーページ管理モードのドロップダウンリストに4つの生成オプションが表示された「有効性」タブ &#x200B;](assets/mirror-page-generation.png){width="800"}

デフォルトモードのほかに、次のオプションを選択できます。

* **[!UICONTROL ミラーページを強制的に生成]**：このモードを使用すると、配信にミラーページへのリンクが挿入されていなくても、ミラーページを生成します。
* **[!UICONTROL ミラーページを生成しない]**：このモードを使用すると、配信にリンクが存在する場合でも、ミラーページを生成しないようにすることができます。
* **[!UICONTROL メッセージ識別子のみを使用してアクセス可能なミラーページを生成します]**：ミラーページのリンクがメールコンテンツに存在しない場合は、このオプションを使用して、配信ログウィンドウでミラーページのコンテンツへのアクセスを有効にします（以下で詳しく説明します）。

## 受信者のミラーページの確認 {#mirror-page-access}

パーソナライゼーションデータを使用して、配信の特定の受信者のミラーページのコンテンツにアクセスできます。

このミラーページにアクセスするには：

1. 配信を送信したら、その配信を開きいて「**[!UICONTROL 配信]**」タブを参照します。

1. 受信者を選択し、「**[!UICONTROL このメッセージのミラーページを表示…]**」リンクをクリックします。

   ![&#x200B; ログが選択され、左下の「このメッセージリンクのミラーページを表示」が表示された配信ログ &#x200B;](assets/mirror-page-display.png){width="800"}

   ミラーページは、選択した受信者のパーソナライゼーションデータと共に、専用の画面に表示されます。
