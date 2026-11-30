---
product: campaign
title: パイプラインの監視
description: パイプラインのモニタリング
feature: Triggers
version: Campaign v8, Campaign Classic v7
audience: integrations
content-type: reference
level: Intermediate, Experienced
exl-id: 84399496-33fd-4936-85e7-32de8503740f
TQID: 'https://experienceleague.adobe.com/JfrzR2a-nKDQBMQJlZ8snVIEavWU1FdJ-oPR-K3RaSg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 7061094293c7c6c0d43219463dd81edf76a9e3fb
workflow-type: tm+mt
source-wordcount: '492'
ht-degree: 100%
---
# パイプラインのモニタリング {#pipeline-monitoring}



[!DNL pipelined] ステータス Web サービスは、[!DNL pipelined] プロセスのステータスに関する情報を提供します。

ブラウザーを使用して手動でアクセスするか、監視アプリケーションを使用して自動的にアクセスすることができます。

情報は REST 形式です（以下で説明します）。

![](assets/triggers_8.png)

## 指標 {#indicators}

この節では、ステータス Web サービスの指標を示します。

監視対象として推奨される指標はハイライト表示されています。

* consumer：トリガーを取り込むクライアントの名前。 パイプラインオプションで設定されます。
* http-request
  * last-alive-ms-ago：接続が確認されてからの経過時間（ミリ秒）。
  * last-failed-cnx-ms-ago：前回接続が確認できなかった時からの経過時間（ミリ秒）。
  * pipeline-host：パイプラインデータの取り込み元のホストの名前。
* pointer
  * current-offsets：子スレッドごとの、パイプラインへのポインターの値。
  * last-flush-ms-ago：トリガーが一括取得されてからの経過時間（ミリ秒）。
  * next-offsets-flush：終了時に次のバッチまで待機する時間。
  * processed-since-last-flush：前回のバッチで処理されたトリガーの数。
* routing
  * triggers：取得したトリガーのリスト。 [!DNL pipelined] オプションで設定されます。
* stats
  * average-pointer-flush-time-ms:1 バッチのトリガーの平均処理時間。
  * average-trigger-processing-time-ms：トリガーデータの解析に費やされた平均時間。
  * bytes-read：プロセスの開始以降にキューから読み取られたバイト数。
  * current-messages：キューから取り出されて処理待ちになっている保留中メッセージの現在の数。 **この指標はゼロに近くなるようにしてください**。
  * current-retries：処理に失敗し再試行を待機しているメッセージの現在の数。
  * peak-messages：プロセスの開始以降に処理されてきた保留メッセージの最大数。
  * pointer-flushes：開始以降に処理されたメッセージのバッチ数。
  * routing-JS-custom：カスタム JS で処理されたメッセージの数。
  * trigger-discarded: 処理エラーが原因で再試行が多すぎるために破棄されたメッセージの数。
  * trigger-processed：エラーなく処理されたメッセージの数。
  * trigger-received：キューから受信したメッセージの数。

これらの統計情報は、処理スレッドごとに表示されます。

* average-trigger-processing-time-ms：トリガーデータの解析に費やされた平均時間。
* is-JS-processor：スレッドがカスタム JS を使用する場合は値「1」。
* trigger-discarded: 処理エラーが原因で再試行が多すぎるために破棄されたメッセージの数。 **この指標はゼロになるようにしてください**。
* trigger-failures：JS の処理エラーの数。 **この指標はゼロになるようにしてください**。
* trigger-received：キューから受信したメッセージの数。

* settings：これらは設定ファイルで指定されます。
  * flush-pointer-msg-count:：バッチ内のメッセージ数。
  * flush-pointer-period-ms：2 回のバッチ間の間隔（ミリ秒）。
  * processing-threads-JS：カスタム JS を実行する処理スレッドの数。
  * retry-period-ms：処理エラーが発生した場合の 2 回の再試行間の時間。
  * retry-validity-duration-ms：処理が再試行されてからメッセージが破棄されるまでの時間。
  * パイプラインメッセージレポート

## パイプラインメッセージレポート {#pipeline-report}

このレポートには、過去 5 日間の 1 時間あたりのメッセージ数が表示されます。

![](assets/triggers_9.png)
