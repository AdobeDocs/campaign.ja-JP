---
product: campaign
title: 一般的なインポートのサンプル
description: インポートジョブを使用して実行できる一般的なインポートについて説明します
feature: Data Management
version: Campaign v8, Campaign Classic v7
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 4582b524-2b6d-484c-bace-29d2e69f60e9
TQID: 'https://experienceleague.adobe.com/NkKTg-a9jjxPxMawe-IUgd9V99qaoxUwWaM3-h4aUf0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1150'
ht-degree: 96%
---
# 一般的なインポートのサンプル {#import-operations-samples}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;受信者のリストを読み込む、テキストファイルから新しいレコードを読み込む、レコードを更新、挿入、またはエンリッチする方法を説明します。これにより、データベースまたはテキストファイル内の値を優先できます。

>[!ENDSHADEBOX]

## 受信者のリストからのインポート {#example--import-from-a-list-of-recipients}

リストの概要から受信者のリストを作成して提供するには、次の手順に従います。

1. リストの作成

   * Adobe Campaign ホームページの&#x200B;**[!UICONTROL プロファイルとターゲット]**&#x200B;メニューで「**[!UICONTROL リスト]**」リンクをクリックします。
   * 「**[!UICONTROL 作成]**」をクリックし、次に「**[!UICONTROL リストをインポート]**」ボタンをクリックします。

1. インポートするファイルの選択

   「**[!UICONTROL ローカルファイル]**」フィールドの右側にあるフォルダーをクリックし、インポートするリストを含むファイルを選択します。

   ![](assets/s_ncs_user_import_example00_01.png)

1. リスト名および保存

   リストの名前を入力し、リストを保存するディレクトリを選択します。

   ![](assets/s_ncs_user_import_example00_02.png)

1. インポートの開始

   「**[!UICONTROL 次へ]**」をクリックしてから「**[!UICONTROL 開始]**」をクリックし、リストのインポートを開始します。

   ![](assets/s_ncs_user_import_example00_03.png)

## テキストファイルからの新しいレコードのインポート {#example--import-new-records-from-a-text-file-}

テキストファイルに保存されている新しい受信者プロファイルを Adobe Campaign データベースにインポートするには、次の手順に従います。

1. テンプレートの選択

   * Adobe Campaign ホームページから、**[!UICONTROL プロファイルとターゲット]**&#x200B;リンクをクリックし、**[!UICONTROL ジョブ]**&#x200B;をクリックします。 ジョブのリストの上にある「**[!UICONTROL 新しいインポート]**」をクリックします。
   * デフォルトで選択されている「**[!UICONTROL 新しいテキストのインポート]**」テンプレートのままにします。
   * ラベルおよび説明を変更します。
   * 「**[!UICONTROL 簡易インポート]**」を選択します。
   * デフォルトのジョブフォルダーのままにします。
   * 「**[!UICONTROL 詳細設定パラメーター]**」をクリックし、「**[!UICONTROL トレースモード]**」オプションを選択して、実行中にインポートの詳細を表示します。

1. インポートするファイルの選択

   「**[!UICONTROL ローカルファイル]**」フィールドの右側にあるフォルダーをクリックし、インポートするファイルを選択します。

   ![](assets/s_ncs_user_import_example01_01.png)

1. フィールドの関連付け

   **[!UICONTROL 宛先フィールドを推測]**&#x200B;アイコンをクリックして、ソースと宛先スキーマを自動的にマッピングします。 このウィンドウの情報を確認してから、「**[!UICONTROL 次へ]**」をクリックします。

   ![](assets/s_ncs_user_import_example03_01.png)

1. 紐付け

   * **受信者（nms:recipient）**&#x200B;テーブルに移動します。
   * 「**[!UICONTROL 挿入]**」操作を選択し、その他のフィールドはデフォルト値のままにします。

     ![](assets/s_ncs_user_import_example04_01.png)

1. 受信者のインポート

   * 必要に応じて、レコードのインポート先フォルダーを指定します。

     ![](assets/s_ncs_user_import_example05_01.png)

1. インポートの開始

   * 「**[!UICONTROL 開始]**」をクリックします。

     エディターの中央の領域で、インポート操作が成功したこと、および処理されたレコード数を確認することができます。

     ![](assets/s_ncs_user_import_example06_01.png)

     「**[!UICONTROL トレース]**」モードでは、ソースファイル内の各レコードのインポートの詳細をトラッキングできます。 そのためには、ホームページから「**[!UICONTROL プロファイルとターゲット]**」、「**[!UICONTROL プロセス]**」の順にクリックし、該当するインポートを選択して、「**[!UICONTROL 一般]**」、「**[!UICONTROL ジャーナル]**」および「**[!UICONTROL 却下]**」の各タブを調べます。

     * インポートの進捗状況の確認

       ![](assets/s_ncs_user_import_example07_01.png)

     * 各レコードのプロセス表示

       ![](assets/s_ncs_user_import_example07_02.png)

## 受信者の更新と挿入 {#example--update-and-insert-recipients}

データベース内の既存のレコードを更新し、テキストファイルから新しいレコードを作成します。 この手順の例を示します。

1. テンプレートの選択

   前述の例 2 で説明した手順を繰り返します。

1. インポートするファイル

   インポートするファイルを選択します。

   この例では、ファイルの最初のラインの概要から、ファイルには 3 レコードの更新と 1 レコードの作成が含まれていることがわかります。

   ![](assets/s_ncs_user_import_example02_02.png)

1. フィールドの関連付け

   前述の例 2 の手順を適用します。

1. 紐付け

   * デフォルトで選択されている「**[!UICONTROL 更新または挿入]**」のままにします。
   * データベース内の既存のデータがテキストファイルのデータで変更されるように、「**[!UICONTROL 重複の管理]**」フィールドは「**[!UICONTROL 更新]**」オプションのままにします。
   * 「**[!UICONTROL 生年月日]**」、「**[!UICONTROL 名]**」および「**[!UICONTROL 会社]**」の各フィールドを選択し、それらに紐付けキーを割り当てます。

     ![](assets/s_ncs_user_import_example04_02.png)

1. インポートの開始

   * 「**[!UICONTROL 開始]**」をクリックします。

     トラッキングウィンドウで、インポートが成功したこと、および処理されたレコード数を確認することができます。

     ![](assets/s_ncs_user_import_example06_02.png)

   * 受信者テーブルを調べ、この操作によってレコードが変更されたことを確認します。

     ![](assets/s_ncs_user_import_example06_03.png)

## 外部ファイルの値による値のエンリッチメント {#example--enrich-the-values-with-those-of-an-external-file}

データベーステーブル内のフィールドをテキストファイル内の値で更新しますが、その際、データベースに含まれている値が優先されるようにします。

この例では、テキストファイル内の一部のフィールドは値を含んでいますが、データベース内の対応するフィールドは空です。 その他のフィールドは、データベース内の値とは異なる値を含んでいます。

* インポートするテキストファイルのコンテンツ

  ![](assets/s_ncs_user_import_example02_03.png)

* インポート前のデータベースステータス

  ![](assets/s_ncs_user_import_example06_04.png)

次の手順に従います。

1. テンプレートの選択

   前述の例 2 の手順を適用します。

1. インポートするファイル

   インポートするファイルを選択します。

1. フィールドの関連付け

   前述の例 2 の手順を適用します。

   ファイルの最初のラインのプレビューから、ファイルには特定のレコードの更新が含まれていることがわかります。

1. 紐付け

   * テーブルに移動し、「**[!UICONTROL 更新]**」操作を選択します。
   * 「**[!UICONTROL コピーの管理]**」フィールドのオプション「**[!UICONTROL エンティティを却下]**」を選択します。
   * データベース内の既存のデータがテキストファイルのデータで変更されるように、「**[!UICONTROL 重複の管理]**」フィールドは「**[!UICONTROL 更新]**」オプションのままにします。
   * 「**[!UICONTROL 姓（@lastName）]**」ノードにカーソルを置き、「**[!UICONTROL 宛先が空の場合にのみ更新]**」オプションを選択します。
   * 「**[!UICONTROL 会社（@company）]**」ノードに対して、この操作を繰り返します。
   * 紐付けキーを「**[!UICONTROL 生年月日]**」、「**[!UICONTROL 電子メール]**」および「**[!UICONTROL 名]**」フィールドに割り当てます。

     ![](assets/s_ncs_user_import_example04_03.png)

1. インポートの開始

   「**[!UICONTROL 開始]**」をクリックします。

   受信者テーブルを調べ、インポートによってレコードが変更されたことを確認します。

   ![](assets/s_ncs_user_import_example06_05.png)

   空であった値のみがテキストファイルの値に置き換えられていますが、データベース内の既存の値はインポートファイルの値で上書きされていません。

## 外部ファイルの値による値の更新とエンリッチメント {#example--update-and-enrich-the-values-from-those-in-an-external-file}

データベーステーブル内のフィールドをテキストファイル内の値で更新しますが、その際、テキストファイルに含まれている値が優先されるようにします。

この例では、テキストファイル内の一部のフィールドは値が空ですが、データベース内の対応するフィールドは値を含んでいます。 その他のフィールドは、データベース内の値とは異なる値を含んでいます。

* インポートするテキストファイルのコンテンツ

  ![](assets/s_ncs_user_import_example02_04.png)

* インポート前のデータベースステータス

  ![](assets/s_ncs_user_import_example06_07.png)

1. テンプレートの選択

   前述の例 2 の手順を適用します。

1. インポートするファイル

   インポートするファイルを選択します。

   ファイルの最初のラインのプレビューから、ファイルには特定のレコードの空のフィールドおよび更新が含まれていることがわかります。

1. フィールドの関連付け

   前述の例 2 の手順を適用します。

1. 紐付け

   * テーブルに移動し、「**[!UICONTROL 更新]**」を選択します。
   * 「**[!UICONTROL コピーの管理]**」フィールドのオプション「**[!UICONTROL エンティティを却下]**」を選択します。
   * データベース内の既存のデータがテキストファイルのデータで変更されるように、「**[!UICONTROL 重複の管理]**」フィールドは「**[!UICONTROL 更新]**」オプションのままにします。
   * 「**[!UICONTROL アカウント番号（@account）]**」ノードにカーソルを置き、オプション「**[!UICONTROL 空の値を考慮]**」を選択します。
   * 「**[!UICONTROL 生年月日]**」、「**[!UICONTROL 電子メール]**、「**[!UICONTROL 名]**」の各フィールドを選択し、それらに紐付けキーを割り当てます。

     ![](assets/s_ncs_user_import_example04_04.png)

1. インポートの開始

   * 「**[!UICONTROL 開始]**」をクリックします。
   * 受信者テーブルを調べ、操作によってレコードが変更されたことを確認します。

     ![](assets/s_ncs_user_import_example06_06.png)

     テキストファイルの空であった値によって、データベースの値は上書きされています。 データベースの既存の値は、手順 4 で重複について選択した「**[!UICONTROL 更新]**」オプションに従って、インポートファイルの値で更新されました。
