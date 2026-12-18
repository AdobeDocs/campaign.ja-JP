---
product: campaign
title: ファイル転送
description: ファイル転送ワークフローアクティビティの詳細を説明します
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 794de398-f35d-4c2b-af29-d6fd38eb9394
TQID: 'https://experienceleague.adobe.com/VeDBB3FCIUIkD-IEdPlUtjhX9CKFiQptIH-eys-iG2o'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 79%
---
# ファイル転送{#file-transfer}

>[!BEGINSHADEBOX]

**このページでは：** ファイル転送アクティビティを使用して、Azure Blob Storage、S3、FTP、またはSFTPを使用してサーバー上でファイルを受信または送信できるように、ファイルのダウンロード、アップロード、ファイルの有無のテスト、およびファイルの一覧表示を行う方法について説明します。

>[!ENDSHADEBOX]

「**ファイル転送**」アクティビティでは、ファイルの送受信、ファイルの有無の確認、サーバー上のファイルのリストアップが可能です。 Azure Blob Storage、Amazon Simple Storage Service (S3)、FTP、SFTP のいずれかのプロトコルを使用します。
S3、Azure Blob Storage、SFTP 接続のいずれかを使用すると、Adobe のリアルタイム顧客データプラットフォームで、セグメントデータを Adobe Campaign にインポートすることもできます。 詳しくは、[このドキュメント](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=ja){target="_blank"}を参照してください。

## プロパティ {#properties}

「**[!UICONTROL アクション]**」フィールドのドロップダウンリストで、アクティビティのアクションを選択します。

![&#x200B; ファイル転送アクティビティのアクション ドロップダウン：ファイルのダウンロード、ファイルのアップロード、ファイルが存在するかどうかをテスト、ファイルのリスト &#x200B;](assets/file_transfert_action.png)

設定は、選択したアクションによって異なります。

1. **ファイルの受信**

   リモートサーバーからファイルをダウンロードするには、「**[!UICONTROL アクション]**」フィールドの「**[!UICONTROL ファイルのダウンロード]**」を選択します。 URL を該当するフィールドに入力する必要があります。

   ![&#x200B; アクションが「ファイルのダウンロード」に設定され、リモートサーバーセクション &#x200B;](assets/file_transfert_edit.png)のURL フィールドが設定されたファイル転送アクティビティ

   「**[!UICONTROL 外部アカウントを使用]**」のチェックボックスをオンにして、ツリーの&#x200B;**[!UICONTROL 管理／プラットフォーム／外部アカウント]**&#x200B;ノードに設定されている Azure Blob storage アカウント、S3 アカウント、FTP アカウントまたは SFTP アカウントからアカウントを選択します。 次に、ダウンロードするファイルが含まれているサーバーのディレクトリを指定します。

   ![外部アカウントの使用チェック、外部アカウントの選択、サーバーフォルダーを含むリモートサーバーセクション &#x200B;](assets/file_transfert_edit_external.png)

1. **ファイル転送**

   ファイルをサーバーに送信するには、「**[!UICONTROL アクション]**」フィールドの「**[!UICONTROL ファイルのアップロード]**」を選択します。 エディターの「**[!UICONTROL リモートサーバー]**」セクションで、ターゲットサーバーを指定します。 パラメーターは、上述の ファイルのダウンロードと同じです。

   送信するファイルは、前のアクティビティのものを指定できます。 その場合には、「**[!UICONTROL 前のアクティビティで生成されたファイルを使用]**」オプションを選択する必要があります。

   ![&#x200B; ファイルのアップロードアクションで、以前にチェックしたアクティビティによって生成されたファイルとリモートサーバーのURLを使用](assets/file_transfert_edit_send.png)

   また、このオプションは、その他のファイルを対象とする場合があります。 具体的にファイルを指定するには、このオプションを選択解除し、「**[!UICONTROL 挿入]**」をクリックします。 送信するファイルのパスを指定します。 さらにファイルを追加する場合は、もう一度「**[!UICONTROL 挿入]**」をクリックします。 これで各ファイルにそれぞれタブが作成されます。

   ![以前のアクティビティのオプションがオフになっているSource セクション、追加ボタン、送信するファイルのパスを示すタブ &#x200B;](assets/file_transfert_source.png)

   矢印を使用してタブの順序を変更します。 これでファイルの送信順序を決められます。

   「**[!UICONTROL 送信済みファイルの履歴を保持]**」オプションで、送信済みのファイルをトラッキングできます。 この履歴にはディレクトリからアクセスできます。

1. **ファイルが存在するかどうかをテスト**

   サーバー上のファイルの有無を確認するには、「**[!UICONTROL アクション]**」フィールドの「**[!UICONTROL ファイルが存在するかどうかをテスト]**」オプションを選択します。 リモートサーバーの設定は、ファイルのダウンロードの設定と同じです。 詳しくは、この[節](#properties)を参照してください。

   ![&#x200B; ファイル転送アクティビティ。ファイルが存在するか、外部アカウントとサーバーフォルダーが存在するかをテストするように設定されています](assets/file_transfert_edit_test.png)

1. **ファイルの表示**

   ファイルを表示するには、「**[!UICONTROL アクション]**」フィールドの「**[!UICONTROL ファイルリスト]**」オプションを選択します。 リモートサーバーの設定は、ファイル受信の設定と同じです。 詳しくは、この[節](#properties)を参照してください。

   「**[!UICONTROL ファイルリスト]**」アクションを選択すると、「**[!UICONTROL すべてのファイルを表示]**」オプションが表示されます。このオプションで、イベント変数 **vars.filenames** 内にサーバー上のすべてのファイルを格納できます。変数内のファイル名は `\n` 文字で区切ります。

すべてのファイルを転送する場合、次の 2 つのオプションがあります。

* 「**[!UICONTROL 不明なファイルを処理]**」オプションは、指定したディレクトリにファイルがない場合に有効化されるトランジションを追加します。
* 「**[!UICONTROL エラーを処理]**」オプションについて詳しくは、[エラーを処理](monitor-workflow-execution.md#processing-errors)を参照してください。

「**[!UICONTROL 詳細設定パラメーター]**」リンクを使用して、次のオプションにアクセスできます。

![高度なパラメーターダイアログ：転送後にソースファイルを削除する、セッションログを表示する、パッシブモードを無効にする](assets/file_transfert_advanced.png)

* **[!UICONTROL 転送後にソースファイルを削除]**

  リモートサーバー上のファイルを消去します。 このオプションを選択しない場合は、SFTP ディレクトリにあるアーカイブ済みコンテンツのサイズを手動で監視するようにしてください。

* **[!UICONTROL SSL を使用]**

  SSL プロトコルを使用したファイル転送で、セキュア接続を使用できます。

* **[!UICONTROL セッションログを表示]**

  Azure Blob Storage、S3、FTP または SFTP 転送のログを回復し、ワークフローのログに含めることができます。

* **[!UICONTROL 休止モードを無効にする]**

  データ転送に使用する接続ポートを指定できます。

「**[!UICONTROL ファイル履歴化設定...]**」リンクでアクセスできるオプションについて詳しくは、[Web ダウンロード](web-download.md)（**[!UICONTROL ファイル履歴化]**&#x200B;の手順）を参照してください。

## 入力パラメーター {#input-parameters}

* filename

  送信したファイルの名前を入力します。

## 出力パラメーター {#output-parameters}

* filename

  「**[!UICONTROL 前のアクティビティで生成されたファイルを使用]**」オプションを選択している場合は、受信したファイルの名前をを入力します。
