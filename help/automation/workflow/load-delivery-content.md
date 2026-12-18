---
product: campaign
title: 配信コンテンツの読み込み
description: 配信コンテンツの読み込み
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 08febcbc-1703-4d36-89e1-32c903618084
TQID: 'https://experienceleague.adobe.com/iTopl-qZwqJdSMV-ZiJ3ymveNdCsAb8IR-SXQmt9VhI'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 75%
---
# 配信コンテンツの読み込み{#loading-delivery-content}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;外部アカウントを定義し、S3、FTPまたはSFTP サーバーからHTML ファイルをダウンロードし、配信アクティビティスクリプトを使用して読み込む方法を説明します。これにより、このコンテンツをAdobe Campaign配信に簡単に読み込むことができます。

>[!ENDSHADEBOX]

Amazon S3、FTP または SFTP サーバー上の HTML ファイルに配信コンテンツが格納されている場合、このコンテンツを Adobe Campaign 配信に容易に読み込むことができます。

手順は次のとおりです。

1. Adobe Campaign とコンテンツファイルが格納されている（S）FTP サーバーとの間の接続をまだ定義していない場合、**[!UICONTROL 管理]**／**[!UICONTROL プラットフォーム]**／**[!UICONTROL 外部アカウント]**&#x200B;で S3、FTP または SFTP 外部アカウントを新規作成します。 この外部アカウントで、S3 または（S）FTP サーバーへの接続を確立するために使用するアドレスと資格情報を指定します。

   以下に S3 外部アカウントの例を示します。

   ![AWS S3、サーバー、AWS アクセスキーIDおよびシークレットアクセスキーのフィールドが入力された外部アカウント作成フォーム &#x200B;](assets/delivery_loadcontent_filetransfertexamples3.png)

1. **[!UICONTROL プロファイルとターゲット]**／**[!UICONTROL ジョブ]**／**[!UICONTROL ターゲティングワークフロー]**&#x200B;などから、新しいワークフローを作成します。
1. **[!UICONTROL ファイル転送]**&#x200B;アクティビティをワークフローに追加し、以下を指定して設定します。

   * S3 または（S）FTP サーバーへの接続に使用する外部アカウント。
   * S3 または（S）FTP サーバー上のファイルへのパス。

   ![&#x200B; ファイル転送アクティビティをファイルのダウンロードに設定し、外部アカウントとHTML ファイルへのサーバーフォルダーパスを使用](assets/delivery_loadcontent_filetransfertexample.png)

1. **[!UICONTROL 配信]**&#x200B;アクティビティを追加し、**[!UICONTROL ファイル転送]**&#x200B;アクティビティのアウトバウンドトランジションに接続します。 次のように設定します。

   * 配信：必要に応じて、システム内に既に作成されている特定の配信または既存のテンプレートに基づいた新しい配信を使用します。
   * 受信者：この例では、配信がターゲットを指定するものとします。
   * コンテンツ：前のアクティビティでコンテンツをインポート済みであっても、「**[!UICONTROL 配信で指定]**」を選択します。 リモートサーバー上のファイルから直接コンテンツがインポートされるので、ワークフローの処理時には識別子がなく、インバウンドイベントから取得したものとして識別することができません。
   * 実行するアクション：「**[!UICONTROL 保存]**」を選択して配信を保存すると、ワークフローの実行後に&#x200B;**[!UICONTROL キャンペーン管理]**／**[!UICONTROL 配信]**&#x200B;から配信にアクセスできるようになります。

   ![&#x200B; テンプレートから新しい配信を含む配信アクティビティ、配信で指定されたコンテンツ、およびアクションの保存](assets/delivery_loadcontent_activityexample.png)

1. **[!UICONTROL 配信]**&#x200B;アクティビティの「**[!UICONTROL スクリプト]**」タブで、次のコマンドを追加して、インポートしたファイルのコンテンツを配信に読み込むようにします。

   ```
   delivery.content.html.source=loadFile(vars.filename)
   ```

   delivery.content.html.source=loadFile （vars.filename） ![&#128279;](assets/delivery_loadcontent_script.png) コマンドを使用した配信アクティビティのScript タブ

1. 保存して、ワークフローを実行します。 読み込まれたコンテンツを含む新しい配信が&#x200B;**[!UICONTROL キャンペーン管理]**／**[!UICONTROL 配信]**&#x200B;の下に作成されます。

