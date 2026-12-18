---
title: メールの送信と監視
description: Adobe Campaign でのメール送信の範囲と特異性について説明します。
feature: Email
role: Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: f2c26351-8ed7-498a-ac83-d4c583fb98f3
TQID: 'https://experienceleague.adobe.com/LHKXRb4lBbTL6DVrnsnTIPE-Pj-f5I5qQcG3O57Wz5I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 85%
---
# メールの送信と監視  {#send-and-monitor-emails}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;電子メール配信を監視し、Campaign MTAについて理解し、電子メールフィードバックサービスのステータスに従って、メッセージが正しく送信されたことを確認する方法を説明します。

>[!ENDSHADEBOX]

配信の設定が終わり、送信準備が整ったら、必ず配信分析を実行してください。 [詳細情報](delivery-analysis.md)

完了したら、配信を確定して、メッセージの配信を開始します。

「**配信**」タブから配信の実行を追跡します。このタブには、この配信の詳細または配信のリストからアクセスできます。

## メールの監視 {#email-monitoring}

送信したら、**配信ダッシュボード**&#x200B;で配信のステータスを確認し、配信ログとレポートにアクセスしてメッセージが正しく送信されたことを確認します。

配信ダッシュボードから、処理済みメッセージと配信監査ログを確認できます。 配信ログのメッセージのステータスも制御できます。

[配信ステータス &#x200B;](delivery-statuses.md)の詳細をご覧ください。

>[!NOTE]
>
>配信ステータスは、リアルタイムには表示されません。 メールフィードバックサービスについて詳しくは、[この節](#email-feedback-service)を参照してください。

## Campaign MTA {#mta}

Campaign v8 メール転送エージェント（MTA）は、クラス最高の送信インフラストラクチャを提供し、最高の配信品質、レピュテーション、スループット、レポート、バウンス処理、IP ランプアップおよび接続設定管理を可能にします。

すべての Campaign v8 ユーザーが利用できるもので、スケーラビリティと高い配信スループットを保証し、より多くのメールをより迅速に送信するのに役立ちます。 これは、インターネットサービスプロバイダーからのフィードバックに基づいてメール送信設定をリアルタイムに変更する、新しいアダプティブ配信のテクニックを活用して達成されます。

### 利点

Adobe Campaignでは、高性能なメール配信エンジンである&#x200B;**Enhanced MTA** （メール転送エージェント）を使用しています。

Enhanced MTA には、インボックスの最適な配信率を達成し維持するための高度なバウンス処理と自動配信品質最適化機能が含まれています。

* MTA を使用すると、全体的なスループット速度が劇的に向上し、ソフトバウンスが大幅に減少します。
* Enhanced MTA は最新の MTA テクノロジーを使用して、メール配信の最適なスループット速度を提供します。
* 受け取ったフィードバックに即時に自動的に適応させることで、リアルタイムの配信データを使用した、より正確でインテリジェントなメール配信も実現します。

### バウンス選定

**同期**&#x200B;配信失敗のエラーメッセージについては、 MTA がバウンスのタイプと選定を判断し、その情報を Campaign に返します。

MTA は SMTP バウンスを選定し、その選定結果を Campaign バウンスの理由と選定結果にマッピングしたバウンスコードの形式で Campaign に返します。

>[!NOTE]
>
>現在、**非同期**&#x200B;バウンスは、**[!UICONTROL 受信メール]**&#x200B;ルールを通じて inMail プロセスによって検証されています。

配信エラーについて詳しくは、[Campaign](delivery-failures.md)の配信エラーを参照してください。


### 特定の MX ルール

MX（Mail eXchanger）ルールは、送信サーバーと受信サーバーの間の通信を管理するルールです。

MTA には、独自のメールレピュテーション履歴と、メールの送信元として使用しているドメインから取得するリアルタイムのフィードバックに基づいて、スループットをドメインごとにカスタマイズできる、独自の MX ルールがあります。

### DKIM 署名

Domain Keys Identified Mail（DKIM）は、偽造された送信者アドレス（一般的にスプーフィングと呼ばれます）の検出に使用される認証方法です。

Adobe Campaign では、DKIM のメール認証の署名は MTA が実行します。

DKIMについて詳しくは、[Adobe配信品質のベストプラクティスガイド &#x200B;](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/transition-process/infrastructure.html?lang=ja#authentication){target="_blank"}を参照してください。

## メールフィードバックサービス {#email-feedback-service}

Campaign メールフィードバックサービス（EFS）は、Adobe Campaignで送信された各メール配信のステータスをレポートします。

配信の開始後、Campaign から MTA にメッセージが正常に中継されると、**[!UICONTROL 成功]**&#x200B;のパーセンテージは変更されません。 配信ログには、対象アドレスごとに&#x200B;**[!UICONTROL サービスプロバイダーで受信済み]**&#x200B;ステータスが表示されます。

メッセージが対象プロファイルに実際に配信され、この情報が MTA からリアルタイムでレポートされると、配信ログは、メッセージを正常に受信したアドレスごとに&#x200B;**[!UICONTROL 送信済み]**&#x200B;ステータスを示します。 **[!UICONTROL 成功]**&#x200B;のパーセンテージは、配信が成功するたびに増加します。

MTA からハードバウンスメッセージが報告されると、ログのステータスが&#x200B;**[!UICONTROL サービスプロバイダーで受信済み]**&#x200B;から&#x200B;**[!UICONTROL 失敗]**<!-- and the **[!UICONTROL Bounces + errors]** percentage is increased accordingly-->に変わります。

ソフトバウンスメッセージが MTA から返されても、ログのステータスは変わりません（**[!UICONTROL サービスプロバイダーで受信済み]**&#x200B;のまま）。[エラー理由](delivery-failures.md#delivery-failure-reasons)のみが更新されます<!-- and the **[!UICONTROL Bounces + errors]** percentage is increased accordingly-->。 **[!UICONTROL 成功]**&#x200B;のパーセンテージは変わりません。 その後、ソフトバウンスメッセージが配信[有効期間](https://experienceleague.adobe.com/docs/campaign-classic/using/sending-messages/communication-channels){target="_blank"}中ずっと再試行されます。

* 有効期間の終了前に再試行が成功した場合、メッセージのステータスは&#x200B;**[!UICONTROL 送信済み]**&#x200B;に変わり、それに応じて&#x200B;**[!UICONTROL 成功]**&#x200B;のパーセンテージが増えます。

* それ以外の場合は、ステータスが&#x200B;**[!UICONTROL 失敗]**&#x200B;に変わります。 **[!UICONTROL 成功]**<!--and **[!UICONTROL Bounces + errors]** -->のパーセンテージは変更されません。

>[!NOTE]
>
>ハードバウンスとソフトバウンスについて詳しくは、[&#x200B; メッセージ配信が失敗した理由](delivery-failures.md#delivery-failure-reasons)を参照してください。
>
>配信の一時的なエラー後の再試行について詳しくは、[再試行管理](delivery-failures.md#retries)を参照してください。

次の表に、送信プロセスの各手順で KPI と送信ログのステータスがどのように更新されるかを示します。

| 送信プロセスの手順 | KPI 概要 | 送信ログのステータス |
|--- |--- |--- |
| Campaign から MTA にメッセージが正常に中継される | **[!UICONTROL 成功]**&#x200B;パーセンテージが表示されない（0%から開始） | サービスプロバイダーで受信済み |
| MTA からハードバウンスメッセージが返される | **[!UICONTROL 成功]**&#x200B;のパーセンテージに変更はない | 失敗 |
| ソフトバウンスメッセージが MTA から返される | **[!UICONTROL 成功]**&#x200B;のパーセンテージに変更はない | サービスプロバイダーで受信済み |
| ソフトバウンスメッセージの再試行が成功しました | それに応じて&#x200B;**[!UICONTROL 成功]**&#x200B;のパーセンテージが増加する | 送信済み |
| ソフトバウンスメッセージの再試行に失敗する | **[!UICONTROL 成功]**&#x200B;のパーセンテージに変更はない | 失敗 |
