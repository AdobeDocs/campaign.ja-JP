---
title: Campaign セキュリティのベストプラクティス
description: Campaignの推奨されるセキュア設定ガイダンス
feature: Privacy, PI
role: Developer
level: Beginner
exl-id: 1d593c8e-4b32-4902-93a7-7b18cef27cac
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/u-utzgRutjQjoInyMi2Ow2L2NXyx44P1ru1CLr5Ji5c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
subfeature_v2:
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 328a684d48416caff692ff4348b3fda82a7a3e4a
workflow-type: tm+mt
source-wordcount: '3361'
ht-degree: 58%
---
# Campaign セキュリティのベストプラクティス {#ac-security}

アドビでは、デジタルエクスペリエンスのセキュリティを非常に重要視しています。 セキュリティ対策は、社内のソフトウェア開発と運用プロセスおよびツールに深く根付いており、インシデントを適切な方法で防止、検出、対応するために、部門の枠を超えたチームが厳しくフォローしています。

さらに、パートナー、主要な研究者、セキュリティ研究機関、その他の業界団体との共同作業により、最新の脅威や脆弱性を常に把握し、オファーする製品やサービスに高度なセキュリティ技術を定期的に取り入れています。

>[!NOTE]
>
>**Campaign v8 Managed Cloud Services:** インフラストラクチャ（ネットワーク、サーバー、TLS、パッチ適用）は、Adobeによって管理されます。 このページでは、アクセス管理、認証、インスタンス設定、データ保護、コーディング、運用プラクティスなど、制御できるテナントレベルおよびアプリケーションレベルの設定に焦点を当てます。


## セキュリティチェックリスト {#security-checklist}

次のチェックリストを使用して、設定を推奨されるセキュアなデフォルトに合わせます。

* [&#x200B; アクセス管理](#access-management): セキュリティグループの作成、適切な権限の割り当て、管理者使用の制限、ユーザーごとに1人のオペレーター、定期的なレビュー
* [認証とセッション &#x200B;](#authentication-and-session):Adobe IMS、強力なID ポリシー、セッション タイムアウトの使用
* [&#x200B; インスタンスとネットワークのセキュリティ &#x200B;](#instance-and-network-security):IPCampaign コントロールパネル、URL権限、許可リスト経由のGPG キー
* [&#x200B; データとPIIの保護](#data-and-pii-protection):HTTPS、PII表示制限、パスワード制限、機密ページの保護
* [&#x200B; コーディングガイドライン &#x200B;](#coding-guidelines): ハードコードされたシークレットがありません。入力の検証、パラメーター化されたSQL、Captchas
* [&#x200B; データ制限](#data-restriction)：外部アカウントのパスワードおよび秘密フィールドへのアクセスを制限します
* [運用上およびコンプライアンス &#x200B;](#operational-and-compliance)：このベースラインと定期的に比較し、監査証跡を使用する

### このガイダンスの検索場所 {#public-guidance}

Adobe Campaignは現在、推奨されるセキュア設定ガイダンスを機械読み取り可能な形式で提供していません。 次のドキュメントを使用して、現在の設定と推奨されるセキュアデフォルトを比較できます。

* **このページ** - [Campaign セキュリティのベストプラクティス &#x200B;](#ac-security) （チェックリストと詳細セクション）
* **[キャンペーン設定（FAQ）](../start/campaign-faq-comprehensive.md#settings)** – 設定を推奨されるセキュアなデフォルトと比較します
* **[強化されたセキュリティ アドオン](enhanced-security.md)** - CMKの安全な統合とVPN トンネルの確保
* **[権限の基本を学ぶ](../start/gs-permissions.md)** - アクセスおよび製品プロファイル
* **[PII ビューの制限](../dev/restrict-pi-view.md)** – 機密フィールドへのアクセスを制限する
* **[実装ガイドライン](../start/implement.md)** – 開始する前のセキュリティとプライバシー

## プライバシー

プライバシーを正しく取り扱い、個人データを管理するには、事業を行う地域に適用される法律の範囲内で作業してください。 Adobe Campaignの機能は、[Manage Privacy requests in Campaign](../start/privacy.md)に記載されている規制に準拠するのに役立ちます

### Adobe Experience Cloud プライバシー {#experience-cloud-privacy}

Adobe Campaign は、Adobe Experience Cloud ソリューションの一部です。 Campaign でのプライバシーの扱い方は、次のような Experience Cloud の一般原則に従います。

* **Adobe Experience Cloud を使用する際に収集される情報**

  Adobe Experience Cloud ソリューションを使用する会社は、収集して Adobe Experience Cloud アカウントに送信する情報を選択します。 収集される情報のタイプの例としては、web 閲覧アクティビティ、IP アドレス、モバイルデバイスからの位置情報、キャンペーン成功率、購入品目、買い物かごに入れた品目などがあります。

  >[!NOTE]
  >
  >すべてのアドビ製品について、Campaign はアプリと web サイトのユーザーに関する情報を収集します。 詳しくは、[アドビのプライバシーポリシー](https://www.adobe.com/jp/privacy/policy.html)を参照してください。

* **Adobe Experience Cloud を使用した情報収集の仕組み**

  * Adobe Experience Cloud ソリューションでは、情報を収集できるように、web ビーコン（タグやピクセルとも呼ばれます）などの Cookie および同様のテクノロジーを使用します。 Adobe CampaignのCookieとトラッキング機能について詳しくは、[&#x200B; トラッキング機能](#tracking-capabilities)を参照してください。
  * モバイルアプリで Adobe Experience Cloud テクノロジーを使用することもできます。 Campaign を使用してモバイル配信を送信する方法について詳しくは、[SMS チャネル](../send/sms/sms-channel.md)とモバイルアプリのチャネルを参照してください。

* **Adobe Experience Cloudの使用に関するユーザーのプライバシーに関する選択**

  Adobeでは、顧客のプライバシーポリシーに次の項目を記載するよう求めています。

  * Adobe Experience Cloud に関連するプライバシー方針
  * Adobe Experience Cloud に関連して、ユーザーが情報の収集や使用に関する環境設定をおこなう方法

Adobe Experience Cloud のプライバシーについて詳しくは、[このページ](https://www.adobe.com/jp/privacy/marketing-cloud.html)を参照してください。

## 個人データとペルソナ {#personal-data}

プライバシーを管理する場合、どのデータを誰がどのように扱うかを定義することが重要です。
* **個人データ**&#x200B;は、生存する個人を直接または間接的に識別できる情報です。
* **個人の機密データ**&#x200B;は、個人の人種、政治観、宗教的信念、犯罪歴、遺伝情報、健康データ、性的嗜好、生体認証情報、および労働組合の組合員に関する情報です。

Campaignを、あるシステムから別のシステムにオーディエンスを転送できる他の[!DNL Adobe CX Enterprise] ソリューション（[Adobe Analytics](../connect/ac-aa.md)、[Experience Cloud Audiences](../start/shared-audiences.md)、Campaign Standardなど）と統合する場合、または[CRM Connector](../../automation/workflow/crm-connector.md)を介して他のソリューションと統合する場合は、個人データの保護に細心の注意を払う必要があります。

[主な規制](#privacy-regulations)では、データを管理する様々なエンティティを以下のように定義しています。

* **データ管理者**&#x200B;は、個人データの収集、使用、共有の方法と目的を決定する権限を有する関係者です。

* **データ処理者**&#x200B;は、データ管理者の指示に従って個人データを収集、使用、または共有する個人または関係者です。

* **データ主体**&#x200B;は、個人データが収集、使用、共有され、その個人データを参照して直接または間接的に識別できる、生存する個人のことです。

したがって、個人データを収集し共有する会社はデータ管理者で、そのクライアントはデータ主体です。Adobe Campaign は、お客様の指示に従って個人データを処理する際に、データ処理者として機能します。 [プライバシーリクエスト](#privacy-requests)を管理する場合など、データ主体との関係を処理するのはデータ管理者側の責任となるため注意が必要です。

### ユースケースシナリオ {#use-case-scenario}

さまざまなペルソナがどのように関わり合っているかを説明するため、GDPR の顧客体験の高レベルの使用例を以下に示します。

この例では、航空会社が Adobe Campaign の顧客です。 この会社が&#x200B;**データ管理者**&#x200B;で、この航空会社のすべての利用者が&#x200B;**データ主体**&#x200B;です。 ここで、Laura はこの航空会社の利用者です。

この例のペルソナは以下の通りです。

* **Laura** は&#x200B;**データ主体**&#x200B;で、 航空会社からメッセージを受け取る受信者です。 Laura はリピーターですが、ある時点で、航空会社からのパーソナライズされた広告やマーケティングメッセージの受信を希望しないことにしました。 そのため、航空会社に（所定のプロセスに基づいて）リピーター番号を削除するよう要求します。

* **Anne** は航空会社の&#x200B;**データ管理者**&#x200B;です。 Laura のリクエストを受け取り、このデータ主体を識別するための有意な ID を取得して、リクエストを Adobe Campaign に送信します。

* **Adobe Campaign** は&#x200B;**データ処理者**&#x200B;です。

![&#x200B; プライバシーリクエストフロー：Lauraがリクエストを送信し、AnneがAdobe Campaignに問い合わせ、結果が返され、AnneがLauraに応答します](assets/privacy-gdpr-flow.png)

この例での一般的なフローを以下に示します。

1. **データ主体**（Laura）は GDPR リクエストを&#x200B;**データ管理者**&#x200B;にメール、カスタマーケア、Web ポータルのいずれかを利用して送付します。

1. **データ管理者**（Anne）はこの GDPR リクエストをインターフェイスまたは API を使用して Campaign に登録します。

1. **データ処理者**（Adobe Campaign）が情報を受け取ると、GDPR リクエストに対するアクションを実行し、応答または確認通知を&#x200B;**データ管理者**（Anne）に送信します。

1. **データ管理者**（Anne）は情報を受け取り、それを&#x200B;**データ主体**（Laura）に返します。

## データの取得 {#data-acquisition}

Adobe Campaign を使用すると、個人情報や機密情報などのデータを収集できます。 したがって、受信者の同意を得てこれを監視することが重要になります。

* 受信者は常に通信の受信に同意するようにします。 これをおこなうには、できるだけ早くオプトアウトリクエストを守り、二重のオプトインプロセスを通じて同意を確認します。 詳しくは、[二重のオプトインを備えた購読フォームの作成](../dev/web/use-cases-web-forms.md)を参照してください。
* 不正なリストを読み込まず、シードアドレスを使用して、クライアントファイルが不正に使用されていないことを確認してください。 詳しくは、[シードアドレスについて](https://experienceleague.adobe.com/ja/docs/campaign-classic/using/sending-messages/using-seed-addresses/about-seed-addresses){target=_blank}を参照してください。
* 同意と権限の管理を通じて、受信者の好みを追跡し、組織内の誰がどのデータにアクセスできるかを管理できます。 詳しくは、[同意、リテンション、役割](#consent)を参照してください。
* 受信者からのプライバシーリクエストを円滑に処理して管理します。 詳しくは、[&#x200B; プライバシーリクエスト &#x200B;](#privacy-requests)を参照してください。

## プライバシー管理 {#privacy-management}

プライバシー管理とは、プライバシー規制（GDPR、CCPAなど）の遵守に役立つあらゆるプロセスとツールを指します。

Adobe Campaign では、プライバシー管理に関する様々な機能を提供しています。
* 同意の管理、データ保持、ユーザーの役割： [同意、保持および役割](#consent)を参照してください。
* プライバシーリクエスト（アクセスする権利と忘れられる権利）： [&#x200B; プライバシーリクエスト &#x200B;](#privacy-requests)を参照してください。
* 個人情報の販売のオプトアウト（CCPA 固有）： [個人情報の販売に対するオプトアウト （CCPA） &#x200B;](../start/privacy-ccpa.md)を参照してください。

プライバシー規制への対応を確保するためにAdobe Campaignが提供する5つの主な機能は、**アクセス権**、**削除権**、**同意管理**、**データ保持**&#x200B;および&#x200B;**権限管理**&#x200B;です。

![Adobe Campaignの5つの主要なプライバシー機能の図：アクセス権、削除権、同意管理、データ保持および権限管理](assets/privacy-gdpr-use-cases.png)

Campaignの主なプライバシー機能と関連するペルソナの例については、[個人データとペルソナ &#x200B;](#personal-data)を参照してください。

### プライバシー管理に関する規制 {#privacy-regulations}

Adobe Campaign の機能により、次の規制を遵守できるようになります。

* **GDPR**（一般データ保護規則）は欧州連合（EU）で施行されているプライバシー保護法律で、EU 諸国のデータ保護要件を現代の状況に合わせて整合化することを目的としています。
* **CCPA**（カリフォルニア州消費者プライバシー法）は、カリフォルニア州民に個人情報に関する新しい権利を提供し、カリフォルニア州でビジネスを行う特定の事業者に対してデータ保護の責任を課します。
* **PDPA**（個人情報保護法）は、タイの新しいプライバシー法で、データ保護要件を現代の状況に合わせて整合化することを目的としています。
* **LGPD**（Lei Geral de Proteção de Dados、一般データ保護法）は、ブラジルで個人データを収集および処理するすべての会社に対して適用されます。
* **CASL** （カナダの迷惑メール防止法）は、カナダに送受信されるすべてのメッセージを対象としていますが、カナダ経由で送信されるメッセージは含まれていません。
* **VCDPA**（バージニア州消費者データ保護法）および **CPA**（コロラド州プライバシー法）は、これらの州内でビジネスを行っている、またはこれらの州の居住者を対象としているすべての会社に対して適用されます。

これらすべての規則は、前述の各地域または国に居住するデータ主体のデータを保持する Adobe Campaign のお客様が対象となります。

### 同意、保持、役割 {#consent}

Adobe Campaign には、プライバシーに不可欠な重要な機能が最初から用意されています。

* **同意の管理**：購読管理プロセスを通じて、受信者の環境設定を管理し、どの受信者がどの購読タイプにオプトインしたかを追跡できます。 詳しくは、[購読について](../../automation/workflow/subscription-services.md)を参照してください。
* **データ保持**：すべてのビルトインの標準ログテーブルには事前に設定された保存期間があり、通常、データのストレージは 6 か月以下に制限されます。 その他の保存期間は、ワークフローで設定できます。 詳しくは、アドビのコンサルタントまたは技術管理者にお問い合わせください。

  組み込みテーブルのデフォルトの保持期間は以下のとおりです。 リテンション設定は、実装時にAdobeの技術管理者が設定し、お客様の要件に応じて実装ごとに値が異なる場合があります。

  * **統合されたトラッキング**：1 年
  * **配信ログ**：6 か月
  * **トラッキングログ**：1 年
  * **削除された配信**：1 週間
  * **却下をインポート**：6 か月
  * **訪問者プロファイル**：1 か月
  * **オファーの提案**：1 年
  * **イベント**：1 ヶ月
  * **イベント処理の統計**：1 か月
  * **アーカイブしたイベント**：1 年
  * **無視されたパイプラインイベント**：1 か月
  * **動的レポート**：13 か月

  標準ワークフロー機能を使用して、任意のカスタムテーブルの保持期間を設定することもできます。
* **権限管理**：Adobe Campaign では、事前作成された役割またはカスタムの役割を使用して、様々な Campaign オペレーターに割り当てられている権限を管理できます。 これにより、会社内で様々なタイプのデータにアクセス、変更、エクスポートできるユーザーを管理できます。 詳しくは、[アクセス管理について](https://experienceleague.adobe.com/ja/docs/campaign-classic/using/installing-campaign-classic/security-privacy/access-management){target=_blank}を参照してください。

![&#x200B; サブスクリプション管理：受信者は、Adobe Campaignで管理するサブスクリプションにオプトインします。](assets/privacy-consent-management.png)

![権限管理：オペレーターには、データへのアクセス、変更、書き出しを制御できる事前定義済みまたはカスタムの役割が割り当てられます。](assets/privacy-user-management.png)

### プライバシーリクエスト {#privacy-requests}

Adobe Campaign には、特定のプライバシーリクエストに対するデータ管理者としての準備を容易にするためのその他の機能が用意されています。

* **アクセスする権利**&#x200B;とは、データ主体がデータ管理者に、自分に関する個人データが処理されているかどうか、また処理されている場合はその場所と目的について確認できることを指します。

* 「**忘れられる権利**」（削除要求）により、データ主体はデータコントローラーに個人データを消去させることができます。

**アクセス**&#x200B;および&#x200B;**削除**&#x200B;要求は、[&#x200B; キャンペーンのプライバシー要求の管理](../start/privacy.md)に表示されます。

これらの要求を作成するための実装手順について詳しくは、[Campaignでのプライバシーリクエストの管理](../start/privacy.md)を参照してください。

## トラッキング機能 {#tracking-capabilities}

### Cookie {#cookies}

Adobe Campaign では、トラッキング機能により 3 種類の Cookie（セッション Cookie と 2 つの永続的な Cookie）を使用して配信の受信者による閲覧を追跡できます。

* **セッション** Cookie：**nlid** Cookie には、連絡先に送信されるメールの識別子（**broadlogId**）およびメッセージテンプレートの識別子（**deliveryId**）が含まれています。 Adobe Campaign が送信したメールに含まれている URL を連絡先のユーザーがクリックすると追加され、この連絡先での web 上の行動をトラッキングできるようになります。 このセッション Cookie は、ブラウザーが閉じられると自動的に消去されます。 連絡先のユーザーは、Cookie を拒否するようにブラウザーを設定できます。

* 2 つの&#x200B;**永続的な Cookie**：
  * **UUID** （Universal Unique IDentifier） Cookieは[!DNL CX Enterprise] ソリューション間で共有されています。 設定は 1 回で、新しい値が生成されると、クライアントブラウザーから消滅します。 このCookieを使用すると、Web サイトを訪問したときに[!DNL CX Enterprise] ソリューションとやり取りするユーザーを特定できます。 ランディングページ（不明な顧客アクティビティを受信者に関連付けるため）または配信によって預けることができます。 この Cookie の説明は[このページ](https://experienceleague.adobe.com/docs/core-services/interface/ec-cookies/cookies-mc.html?lang=ja#ec-cookies)で参照できます。
  * **nllastdelid** Cookie（Campaign Classic 20.3 で導入）は、ユーザーがリンクをクリックした最後の配信の **deliveryId** を含む永続的な Cookie です。 この Cookie は、使用されるトラッキングテーブルを識別するために、セッション Cookie がない場合に使用されます。

GDPR（一般データ保護規則）などの規制では、企業は Cookie をインストールする前に web サイトのユーザーから同意を得ることが規定されています。

* ポップアップウィンドウはブラウザーでブロックされていることが多いので、避ける必要があります。

### メッセージトラッキング {#message-tracking}

Adobe Campaignを使用すると、配信の受信者の電子メールの送信と動作（開封数、リンクのクリック数、購読解除など）を追跡できます。詳しくは、[&#x200B; メッセージについて](../start/gs-message.md)を参照してください。

これを行うには、配信ダッシュボードの「トラッキング」タブで配信と受信者の動作の影響を測定できるよう、トラッキング用リンクをメッセージに追加します。 トラッキングデータは、トラッキングインジケーターレポートで解釈されます。 トラッキングについて詳しくは、[&#x200B; メッセージ トラッキングの基本を学ぶ](../send/tracking.md)を参照してください。

### Web トラッキング {#web-tracking}

>[!AVAILABILITY]
>
>Web トラッキングは、Campaign v8では使用できません。 [使用できない機能](../start/v7-to-v8.md#gs-unavailable-features)の使用できない機能について詳しく説明します。

## データとPII保護 {#data-and-pii-protection}

プライバシー設定と強化は、セキュリティを最適化するうえで重要な要素です。 次のベストプラクティスに従ってください。

* **すべてのエンドポイントにHTTPSを使用** - Campaignで使用するすべてのエンドポイント（トラッキング、ミラーページ、web アプリケーション、API）がHTTPS経由で提供されるようにします。
* **PII ビューを制限** - [PII ビュー制限](../dev/restrict-pi-view.md)を使用して、許可されたオペレーターのみがスキーマおよび画面で機密フィールド （電子メール、電話など）を表示できるようにします。
* **暗号化されたパスワードへのアクセスを制限** – 外部アカウントやその他のスキーマのパスワードおよび秘密フィールドへのアクセスを制限して、管理者または最小限のオペレーターのみが表示できるようにします。 以下の[&#x200B; データ制限](#data-restriction)を参照してください。
* **機密ページの保護** - PIIを表示または収集するミラーページ、web アプリケーション、およびランディングページへのアクセスを制限します。オペレーターおよびフォルダーの権限を使用し、必要に応じてキャプチャと同意を行います。

>[!NOTE]
>
>Managed Cloud Services ユーザーの場合は、アドビはお客様と協力して、これらの設定をお客様の環境に実装します。

## アクセス管理 {#access-management}

アクセス管理は、セキュリティ強化の重要な部分です。 主なベストプラクティスは次のとおりです。

* **十分なセキュリティ グループを作成** – 役割に一致するオペレーターグループを定義し、各役割に必要な権限のみを割り当てます。
* **各オペレーターに適切なアクセス権があることを確認してください** – 最小権限の原則を適用します。デフォルトでは、管理またはその他の広範な権限を付与しないでください。
* **管理者演算子の使用を避け、管理者グループに演算子が多すぎないようにします** – 組み込みの管理者アカウントを共有しないでください。説明責任と監査のために、物理ユーザーごとに1人の演算子を作成します。
* **物理ユーザーごとに1人のオペレーター** - アカウントを共有しません。 監査証跡とログが帰属可能になるように、担当者ごとにCampaign オペレーター（Adobe ID）を1人ずつ作成します。
* **高権限の名前付き権限を制限** - **管理**、**プログラム実行** （createProcess）および&#x200B;**SQL**&#x200B;を少数の信頼できるオペレーターにのみ付与します。これらのオペレーターを持つユーザーとその理由を文書化します。
* **アクセスを定期的に確認する** - オペレーター、オペレーターグループ、フォルダーの権限を定期的に確認します。役割が変更されたり、ユーザーが離脱したりすると、アクセスを削除または削減します。
* **製品プロファイルを一貫して使用する** - Admin Consoleの製品プロファイル（オペレーターグループ）にユーザーを割り当てることを好みます。名前の一貫性を維持します（例：`campaign - <instance> - <group>`）。 [権限の基本を学ぶ](../start/gs-permissions.md)を参照してください。
* **Campaign コントロールパネルアクセス** - Campaign v8では、名前に「管理者」を含む製品プロファイルまたは名前付き権限により、Campaign Campaign コントロールパネルへのアクセス権を付与できます。 プロファイル名またはグループ名に「管理者」を使用することは、それらのユーザーがCampaign コントロールパネルアクセス権を持っている必要がない限り避けてください。

権限について詳しくは、[Campaign v8](../start/gs-permissions.md)の権限の概要を参照してください。

## 認証とセッション {#authentication-and-session}

* **Adobe IMSを使用** – すべてのユーザーはAdobe ID （IMS）でログインする必要があります。日常的な操作に従来のログイン/パスワードを使用しないでください。
* **強力なIDおよびパスワードポリシーに依存** - MFAおよびパスワードポリシーにAdmin ConsoleまたはID プロバイダーを使用します。Campaign製品プロファイルに割り当てられているのは、承認済みのユーザーのみです。
* **セッションタイムアウトの設定** – 設定可能な場所（クライアントコンソールなど）で、合理的なセッションタイムアウトを設定し、ワークステーションを離れるときに画面をロックします。

## インスタンスとネットワークのセキュリティ {#instance-and-network-security}

Campaign v8製品Campaign コントロールパネル者は、[Campaign管理者](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=ja){target="_blank"}を使用して、インスタンスレベルのセキュリティを管理します。

* **IP許可リストに加える** - インスタンスへのアクセスに使用するIP接続を管理します。既知のネットワーク（office、VPNなど）に制限し、可能な限り過度に広範囲な範囲を避けます。
* **URL権限** - インスタンスが呼び出す必要があるドメイン（API、トラッキング、外部サービス）にURL権限を制限して、サーバーサイドのリクエストの不正使用のリスクを軽減します。
* **GPG キー** - ファイル転送やその他のユースケースに暗号化を使用する場合は、Campaign コントロールパネルを介してGPG キーを管理し、セキュリティポリシーに従ってローテーションします。

## コーディングのガイドライン {#coding-guidelines}

Adobe Campaign（ワークフロー、JavaScript、JSSP など）で開発する場合、常に次のガイドラインに従います。

* **スクリプト** – 生のSQLを避けようとします。文字列の連結の代わりに、パラメーター化された関数を使用します。 必要なSQL関数のみを許可リストに追加することで、SQL インジェクションを回避します。
* **データモデルを保護** – 名前付き権限を使用して、オペレーターのアクションを制限し、システムフィルター（sysFilter）を追加します。
* **Web アプリケーションにキャプチャを追加** – 公開ランディングページとサブスクリプションページにキャプチャを追加します。
* **秘密鍵をハードコードしないでください** - ワークフロー、JavaScript、またはJSSP内のパスワード、API キー、またはトークンをハードコードしないでください。外部アカウントまたはセキュア設定を使用します。
* **入力の検証とサニタイズ** - Web アプリケーションおよびワークフローパラメーターでのユーザー入力の検証とサニタイズを行って、インジェクションとXSSのリスクを軽減します。
* **SQLの許可リストを使用** - SQLまたはスクリプトの実行が必要な場合は、許可されたSQL関数に許可リストを使用し、文字列連結を介してユーザー入力からクエリを作成しないようにします。

詳しくは、[Adobe Campaign Classic v7 ドキュメント](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/security-privacy/scripting-coding-guidelines.html?lang=ja#installing-campaign-classic){target="_blank"}を参照してください。


## パーソナライゼーション

コンテンツにパーソナライズされたリンクを追加する場合、潜在的なセキュリティギャップを回避するために、URL のホスト名部分にパーソナライゼーションを含めないようにしてください。 次の例は、すべての URL 属性 &lt;`a href="">` または `<img src="">` で使用しないでください。

* `<%= url >`
* `https://<%= url >`
* `https://<%= domain >/path`
* `https://<%= sub-domain >.domain.tld/path`
* `https://sub.domain<%= main domain %>/path`

## データの制限 {#data-restriction}

権限レベルの低い認証ユーザーは暗号化されたパスワードにアクセスできないようにする必要があります。 これには、主に 2 つの方法があります。パスワードフィールドのみへのアクセスを制限する方法と、エンティティ全体へのアクセスを制限する方法です。

この制限により、パスワードフィールドを削除できますが、すべてのユーザーのインターフェイスから外部アカウントにアクセスできます。 詳しくは、[PI ビューの制限](../dev/restrict-pi-view.md)を参照してください。

1. **[!UICONTROL 管理]**／**[!UICONTROL 設定]**／**[!UICONTROL データスキーマ]**&#x200B;に移動します。

1. 新しい&#x200B;**[!UICONTROL スキーマの拡張]**&#x200B;を作成します。

1. **[!UICONTROL 外部アカウント]**（extAccount）を選択します。

1. 最後の画面で、新しい srcSchema を編集して、すべてのパスワードフィールドへのアクセスを制限できます。

   メイン要素（`<element name="extAccount" ... >`）は、次の方法で置き換えることができます。

   ```xml
   <element name="extAccount">
       <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
       <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
   
       <element name="s3Account">
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="awsSecret"/>
       </element>
       <element name="wapPush">
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
       </element>
       <element name="mms">
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
       </element>
   </element>
   ```

   したがって、拡張された srcSchema は次のようになります。

   ```xml
   <...>
       <element name="extAccount">
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
           <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
   
           <element name="s3Account">
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="awsSecret"/>
           </element>
           <element name="wapPush">
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
           </element>
           <element name="mms">
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="password"/>
               <attribute accessibleIf="$(loginId) = 0 or $(login) = 'admin'" name="clientSecret"/>
           </element>
       </element>
   <...> 
   ```

   >[!NOTE]
   >
   >`$(loginId) = 0 or $(login) = 'admin'` を `hasNamedRight('admin')` に置き換えて、管理者権限を持つすべてのユーザーにこれらのパスワードを表示させることができます。

## 運用とコンプライアンス {#operational-and-compliance}

* **安全なベースラインと比較** – このページの推奨事項（および該当する場合は[強化セキュリティアドオン &#x200B;](enhanced-security.md)）と、オペレーターグループ、名前付き権限、フォルダー権限を定期的に比較して、推奨される安全なデフォルトに合わせて比較します。
* **監査証跡を使用** - Campaignの監査証跡を活用して、重要な変更（ワークフロー、配信、キー設定など）を行います。コンプライアンスと保持ポリシーで必要に応じて、ログを保持およびレビューします。
