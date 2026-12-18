---
title: Campaign Standard APIを使用する理由？
description: Campaign Standard APIの詳細と使用方法については、こちらをご覧ください。
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: ef045e5d-cd02-44a0-9a1e-d468483a38d9
TQID: 'https://experienceleague.adobe.com/LQcvDU0T852Mq-1DtFQSsQ-Wpg5eQfh5I7--MsfNBqU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 0%
---
# Campaign Standard APIを使用する理由 {#why-using-campaign-standard-apis}

>[!BEGINSHADEBOX]

**このページでは：** Campaign Standard APIを使用して、既存のシステムとCampaign プラットフォームを統合し、リアルタイムで実際の問題を解決する方法と、事前にデザインされたAPI リクエストをPostmanに読み込む方法について説明します。

>[!ENDSHADEBOX]

Adobe Campaign Standardには、既存のシステムとAdobe Campaignの基盤を連携し、実際の課題をリアルタイムで解決するためのAPIが用意されています。

サインアップページやオプトアウトページなどの公開web サイトをバックエンドシステムに接続して、プロファイル情報を保存する必要があります。 Adobe Campaignのようなバックエンドシステムは、プロファイルデータをに取り込み、カスタムオペレーションを実行する柔軟性と機能を備えています。

例をいくつか紹介します。

* 見込み客オンライン登録。
* 既存顧客プロファイルとマーケティングコミュニケーションの環境設定の管理。
  <!--* Event based transactional communication triggering – order confirmation, booking Itinerary, password reset, etc.-->
* また、カート放棄のメール配信も行います。

新規登録ランディングページを活用すれば、顧客や見込み客が名前とメールアドレスを登録できます。 Adobe Campaign Standardを通じてプロファイル情報とプロファイル設定を収集し、オーディエンスの関心にもとづいてパーソナライズされたメッセージを配信できます。

これらは次の要素で構築されています。

1. キャンペーン API リスナーを使用した登録フォーム。

   ![alt text](assets/apis_uc1.png)

1. チェックボックスに基づいて実行するカスタムアクション。 「特別オファーをメール」を選択した顧客には、通常の登録プロセスと比較して、ギフトクーポン付きの別のカスタムメールが送信されます。

   ![alt text](assets/apis_uc2.png)

1. プロファイルは、電子メールの「詳細を更新」リンクをクリックした後、詳細を変更する場合があります。 これにより、プロファイルが「プロファイルと環境設定の詳細を更新」ページに移動します。 操作を実行するには、プロファイルの詳細（Pkey）がCampaign サーバーに渡され、プロファイルが取得され、表示されます。 プロファイルが「更新」ボタンをクリックすると、情報が（PATCHコマンドを介して）システムに更新されます。

   ![alt text](assets/apis_uc3.png)

Campaign Standard API リクエストについて理解するのに役立つリクエストのコレクションを利用できます。 このJSON形式のコレクションでは、一般的なユースケースを表す事前定義済みのAPI リクエストを提供します。

次の手順では、Campaign Standard データベースにプロファイルを作成するためにコレクションをインポートして使用する手順ごとのユースケースを説明します。

>[!NOTE]
>
>この例ではPostmanを使っています。 ただし、お気に入りのREST クライアントを自由に使用できます。

1. [こちら](https://helpx.adobe.com/content/dam/help/en/campaign/kb/working-with-acs-api/_jcr_content/main-pars/download_section/download-1/KB_postman_collection.json.zip)をクリックして、JSON コレクションをダウンロードします。

1. Postmanを開き、**ファイル** / **読み込み** メニューを選択します。

1. ダウンロードしたファイルをウィンドウにドラッグ&amp;ドロップします。 事前に設計されたAPI リクエストが表示され、使用する準備が整います。

   ![alt text](assets/postman_collection.png)

1. **プロファイルの作成** リクエストをSelectしてから、POST リクエストと&#x200B;**Headers** タブを独自の情報（&lt;ORGANIZATION>、&lt;API_KEY>、&lt;ACCESS_TOKEN>）で更新します。 詳しくは、[API アクセスの設定](setting-up-api-access.md)を参照してください。

   ![alt text](assets/postman_uc1.png)

1. 新しいプロファイルに追加する情報を&#x200B;**Body** タブに入力し、**Send** ボタンをクリックしてリクエストを実行します。

   ![alt text](assets/postman_uc2.png)

1. オブジェクトを作成すると、プライマリキー（PKey）がオブジェクトに関連付けられます。 これは、リクエスト応答やその他の属性に表示されます。

   ![alt text](assets/postman_uc3.png)

1. Campaign Standard インスタンスを開き、プロファイルが作成され、ペイロードのすべての情報が含まれていることを確認します。

   ![alt text](assets/postman_uc4.png)
