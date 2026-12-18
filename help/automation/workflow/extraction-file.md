---
product: campaign
title: データ抽出（ファイル）
description: データ抽出（ (ファイル）) ワークフローアクティビティの詳細を説明します
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8510e879-2862-491f-bc52-ca8f56105932
TQID: 'https://experienceleague.adobe.com/ZTuore2mgh5eLsp9YNJJ2Gzh2Np3KAPz57E-LEMGZU4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '476'
ht-degree: 71%
---
# データ抽出（ファイル）{#extraction-file}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;出力ファイルの名前を付け、データを選択して集計関数を含む列を追加し、ファイルをzipまたは暗号化する後処理を追加して、外部ファイルのワークフローテーブルからデータを抽出できるようにする方法を説明します。

>[!ENDSHADEBOX]

「**[!UICONTROL データ抽出 (ファイル)]**」アクティビティを使用して、ワークフローテーブルから外部ファイルにデータを抽出できます。

>[!CAUTION]
>
>このアクティビティには、抽出されるデータを含めるインバウンドトランジションが必ず必要です。

データ抽出を設定するには、次の手順に従います。

1. 出力ファイルの名前を指定します。この名前には、フィールドの右側にあるパーソナライゼーションボタン経由で挿入される変数を含めることができます。
1. 「**[!UICONTROL ファイルフォーマットを編集...]**」をクリックして、抽出するデータを選択します。

   ![&#x200B; ファイル形式を編集リンクから抽出ファイル形式ウィンドウを開いたデータ抽出（ファイル）アクティビティ。](assets/s_advuser_extract_file_param.png)

   「**[!UICONTROL グループを処理（GROUP BY + HAVING）]**」オプションでは、集計の最終結果をフィルターする手順が追加されます。例えば、所定の注文タイプについて、10 回以上注文した顧客などをフィルターできます。

1. 必要に応じて、結果ファイルの出力用に、「計算結果」や「処理結果」などの新しい列を追加します。 それには、「**[!UICONTROL 追加]**」アイコンをクリックします。

   ![出力列リストの右側に「追加」アイコンが強調表示された抽出ファイル形式ウィンドウ。](assets/s_advuser_extract_file_add_col.png)

   追加した行で、「**[!UICONTROL 式を編集]**」アイコンをクリックして新しい列のコンテンツを定義します。

   ![作成日列に式を編集アイコンが表示された出力列リスト。](assets/s_advuser_extract_file_add_exp.png)

   次に、選択ウィンドウにアクセスします。 「**[!UICONTROL 詳細選択]**」をクリックし、データに適用するプロセスを選択します。

   ![詳細選択ボタンがハイライト表示された受信者フィールドを一覧表示するウィンドウを選択するフィールド。](assets/s_advuser_extract_file_advanced_selection.png)

   リストから目的の式を選択します。

   ![集計関数のプロセスが選択され、最大値オプションが選択された数式タイプ ウィンドウ。](assets/s_advuser_extract_file_agregate_values.png)

データの抽出中に実行する後処理を定義して、ファイルを圧縮または暗号化できます。 これをおこなうには、アクティビティの「 **[!UICONTROL スクリプト]**」タブに目的のコマンドを追加する必要があります。

![後処理コマンドを追加するために「スクリプト」タブがハイライト表示されたデータ抽出（ファイル）アクティビティ。](assets/postprocessing_dataextraction.png)

## 集計関数のリスト {#list-of-aggregate-functions}

使用可能な集計関数のリストは以下のとおりです。

* **[!UICONTROL カウント]**：集計フィールドの重複値など、集計するフィールドの null ではない値を計算します。

  **[!UICONTROL ユニーク]**：集計するフィールドの異なる非 null 値の合計値を計算します（重複する値は計算の前に除外されます）。

* **[!UICONTROL 合計]**：数値フィールドの値の合計を計算します。
* **[!UICONTROL 最小値]**：フィールド（数値その他）の最小値を計算します。
* **[!UICONTROL 最大値]**：フィールド（数値その他）の最大値を計算します。
* **[!UICONTROL 平均]**：数値フィールドの値の平均を計算します。
