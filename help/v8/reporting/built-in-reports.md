---
title: Adobe Campaign のビルトインのレポート
description: ビルトインレポート
feature: Reporting
role: User
level: Beginner
exl-id: b63e6905-3bd4-4de4-9e7e-7638e5fc1192
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RhCg7xBGV7zT23x2WGHFHDPhk3mYF9YB8GPqWLI5Hcs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1361'
ht-degree: 76%
---
# Adobe Campaign のビルトインのレポート {#ootb-reports}

>[!BEGINSHADEBOX]

**このページ：** Campaign ホームページと「レポート」タブから組み込みレポートを開き、データの鮮度とメール配信率を把握して、配信データにすばやくアクセスできるようにする方法を説明します。

>[!ENDSHADEBOX]

このページでは、Adobe Campaign のビルトインのレポートとそれらの内容およびコンテキストの一覧を示します。 Adobe Campaign には、クライアントコンソールまたはインターネットブラウザーからアクセスできる、様々なビルトインのレポートが用意されています。

使用可能なレポートのタイプは次のとおりです。

* プラットフォーム全体のレポート。 [詳細情報](global-reports.md)。
* 配信レポート。 [詳細情報](delivery-reports.md)。

ビルトインのレポートには、Campaign のホームページ、専用のレポートダッシュボードまたは配信リストからアクセスできます。 UI でのレポートの表示方法は、そのコンテキストに応じて異なります。

主なレポートのリストはホームページで使用でき、配信データにすばやくアクセスできます。 このリストは、ニーズに合わせて変更可能です。 また、「**[!UICONTROL レポート]**」タブに独自のレポートを追加する方法についても説明します。

これらのカスタム設定について詳しくは、[&#x200B; レポートへのアクセスを設定する](configuring-access-to-the-report.md)を参照してください。 編集中のレポートに対するその他の考えられるアクションについては、[&#x200B; レポートに対するアクション &#x200B;](actions-on-reports.md)で詳しく説明しています。


## ビルトインレポートへのアクセス {#access-ootb-reports}

Campaign のビルトインレポートにアクセスするには次の手順に従います。

1. Adobe Campaign インターフェイスの「**[!UICONTROL レポート]**」タブを選択します。

   キャンペーンホームで「![&#x200B; レポート」タブが強調表示され、組み込みレポートのグローバルレポートリストが表示されます。](assets/reporting-access-from-home.png)

1. 検索フィールドを使用して、表示されるレポートをフィルターします。

1. 次に、表示するレポートをクリックします。

   ![予算上の検索フィールドでグローバル レポート リストがフィルタリングされ、一致するレポートが開かれることが表示されます。](assets/edit-a-report.png)

1. 画面上部の&#x200B;**[!UICONTROL 戻る]** リンクをクリックして、レポートのリストに戻ります。

   ![&#x200B; レポートのリストに戻るには、「戻る」ボタンが右上に強調表示されたコスト分析レポートを使用します。](assets/back-button.png)

キャンペーンや配信に特有のレポートには、それぞれのダッシュボードからアクセスできます。

![配信ダッシュボードにレポート リンクが強調表示され、配信レポートが一覧表示されます。](assets/reporting-on-delivery.png)

次に示すように、リスト、サービス、オファーなどについて、原則は同じです。

![&#x200B; レポート リンクがハイライト表示されたリスト ダッシュボードで、リスト レポートにアクセスできます。](assets/reporting-on-offer.png)


## データの鮮度とメール配信率 {#data-freshness}

配信レポートは、配信ログとカウンターに基づいています。カウンターは同時に更新されません。

* 配信ログは、ミッドソーシングインスタンスから1時間ごとにマーケティングインスタンスにコピーされ、カウンターは10分ごとに更新されます。 したがって、レポートに表示されるデータは、ソースに応じて少し遅れる可能性があります。
* 電子メールのフィードバックが[電子メールフィードバックサービス（EFS） &#x200B;](../send/send.md#email-feedback-service)によって処理される場合、電子メール配信の&#x200B;**[!UICONTROL 成功率]**&#x200B;は0%で始まり、最初は非表示にすることができます。 メールサービスプロバイダーがメッセージのステータスを報告するにつれて増加します。 ハードバウンスでは、レートがすぐに変更されません（ログは&#x200B;**失敗**）、一時的なバウンスでも変更されず、再試行が成功すると、レートが増加します（ログは&#x200B;**送信済み**）。

## 配信に関するレポート {#reports-on-deliveries}

次の表に、Adobe Campaign によって提供されるビルトインレポートを示します。

これらのレポートの内容について詳しくは、[Adobe Campaign ビルトイン配信レポート &#x200B;](delivery-reports.md)を参照してください。

<table> 
 <tbody> 
  <tr> 
   <td> <strong>ラベルと内部名</strong><br /> </td> 
   <td> <strong>説明</strong><br /> </td> 
   <td> <strong>スキーマ</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> ユーザーアクティビティ（recipientActivity）<br /> </td> 
   <td> 開封数、クリック数およびトランザクション数の時間別の分類。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 配信スループット（throughput）<br /> </td> 
   <td> メッセージ数/時間および M ビット/秒の配信スループットのグラフ。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 配信不能件数とバウンス数（エラー数）<br /> </td> 
   <td> 原因別ドメイン別バウンス数と配信不能件数<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> トラッキング指標（deliveryFeedback）<br /> </td> 
   <td> 受信者の行動をトラッキングするための主要指標の概要。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> トラッキング指標（mobileAppDeliveryFeedback）<br /> </td> 
   <td> モバイルアプリケーションへの配信のトラッキング指標。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> ブラウザー（browserStatistics）<br /> </td> 
   <td> メッセージをクリックした受信者が使用するブラウザーに関する統計。<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> ソーシャルネットワークへの共有（deliveryForward）<br /> </td> 
   <td> 共有アクティビティとメール開封に関する統計。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> ホットクリック（hoturls）<br /> </td> 
   <td> メッセージとクリック率を重ねて表示。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 仮説レポート（deliveryHypothesis）<br /> </td> 
   <td> 配信仮説に関する測定の概要の表示。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 配信統計（statisticsPerDelivery）<br /> </td> 
   <td> メールドメインごとの統計（処理メッセージ数、配信メッセージ数、ハードバウンス数、ソフトバウンス数、クリック数、購読解除数）。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 共有アクティビティの統計（forwardActivities）<br /> </td> 
   <td> 期間ごとの共有アクティビティ数、開封数および購読数の分析。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> トラッキング統計（trackingStatistics）<br /> </td> 
   <td> 開封率、クリック率、トランザクション率に関するレポート。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 配信の概要（deliverySending）<br /> </td> 
   <td> 配信達成度の概要：ターゲット数、除外数および送信メッセージ数。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> 配信の概要（deliveryStatistics）<br /> </td> 
   <td> 選択した配信の概要テーブル : ターゲット、除外および送信されたメッセージ。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> オペレーティングシステム（osStatistics）<br /> </td> 
   <td> メッセージをクリックした受信者が使用するオペレーティングシステムに関する統計。<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> 反応率（deliveryFeedbackSocial）<br /> </td> 
   <td> 配信の反応率および反応の分類。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> URL とクリックスループット（topUrlDelivery）<br /> </td> 
   <td> 最も反応の良い URL および関連するクリックストリーム。<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
 </tbody> 
</table>

## キャンペーンに関するレポート {#reports-on-campaigns}

キャンペーンに関するレポートは **nms:operation** テーブル内のデータに関係します。

<table> 
 <tbody> 
  <tr> 
   <td> <strong>ラベルと内部名</strong><br /> </td> 
   <td> <strong>説明</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> ユーザーアクティビティ（operationRecipientActivity）<br /> </td> 
   <td> 開封数、クリック数およびトランザクション数の時間別の分類（Campaign に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> 配信スループット（operationThroughput）<br /> </td> 
   <td> メール数/時間および M ビット/秒の配信スループットのグラフ（Campaign に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> キャンペーン費用（budgetOperationExpenses）<br /> </td> 
   <td> キャンペーンのライン項目の詳細を表示（Campaign に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> 配信不能件数とバウンス数（operationErrors）<br /> </td> 
   <td> 原因別およびドメイン別バウンス数と配信不能件数（Campaign に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> コストラインの調査（budgetExplorerOperation）<br /> </td> 
   <td> コストラインの記述的分析（MRM に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> トラッキング指標（operationFeedback）<br /> </td> 
   <td> 重要なトラッキング指標の概要 : 開封数、クリック数、トランザクション数（Campaign に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> ソーシャルネットワークへの共有（operationForward）<br /> </td> 
   <td> 共有アクティビティとメール開封に関する統計（Campaign に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> 仮説レポート（operationHypothesis）<br /> </td> 
   <td> キャンペーン配信の仮説測定の概要を表示（Campaign に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> 共有アクティビティの統計（forwardActivityOpt）<br /> </td> 
   <td> 期間ごとの共有アクティビティ数、開封数および購読数の分析（Campaign に依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> 配信の概要（operationStatistics）<br /> </td> 
   <td> キャンペーン配信の概要グラフ : ターゲット数、除外数および送信メッセージ数。<br /> </td> 
  </tr> 
  <tr> 
   <td> URL とクリックスループット（operationTopUrlDelivery）<br /> </td> 
   <td> 最も反応の良い URL および関連するクリックストリーム（Campaign に依存）。<br /> </td> 
  </tr> 
 </tbody> 
</table>

## サービスに関するレポート {#reports-on-services}

サービスに関するレポートは **nms:service** テーブル内のデータに関係します。

<table> 
 <tbody> 
  <tr> 
   <td> <strong>ラベルと内部名</strong><br /> </td> 
   <td> <strong>説明</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> ファン獲得（socialAcquisitionsByWebapp）<br /> </td> 
   <td> 見込み客の獲得を有効にした Web アプリケーションの分析。 ソーシャルマーケティングのアドオンに依存します。<br /> </td> 
  </tr> 
  <tr> 
   <td> 購読の分類（mobileAppDistribution）<br /> </td> 
   <td> モバイルアプリケーションごとのアクティブな購読の分類（モバイルアプリチャネルのアドオンに依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> 購読のトラッキング （subscriptionsProgress）<br /> </td> 
   <td> 情報サービスの購読数の変化。<br /> </td> 
  </tr> 
  <tr> 
   <td> 反応率（socialReactionRate）<br /> </td> 
   <td> 最新の配信の反応率。 ソーシャルマーケティングのアドオンに依存します。<br /> </td> 
  </tr> 
  <tr> 
   <td> 反応率（mobileAppReactivityRate）<br /> </td> 
   <td> 最新の配信の反応率（モバイルアプリチャネルのアドオンに依存）。<br /> </td> 
  </tr> 
 </tbody> 
</table>

## 予算レポート {#budget-reports}

次の表に、Adobe Campaign によって提供されるビルトインレポートを示します。

<table> 
 <tbody> 
  <tr> 
   <td> <strong>ラベルと内部名</strong><br /> </td> 
   <td> <strong>説明</strong><br /> </td> 
   <td> <strong>スキーマ</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> プログラムに関連するコスト（budgetProgramCost）<br /> </td> 
   <td> プログラムコストの分類。<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> 予算の変化（budgetEvolution）<br /> </td> 
   <td> コミットメントレベル別の予算コストの変化。<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> 予算の累積変化（budgetCumulativeEvolution）<br /> </td> 
   <td> 累積された予算コストの進化をコミットメント レベル別に示します。 </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> コストラインの調査（budgetExplorerBudget）<br /> </td> 
   <td> コストラインの記述的分析。<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> コストラインの調査（budgetExplorer）<br /> </td> 
   <td> コストラインの記述的分析。<br /> </td> 
   <td> nms:costLine<br /> </td> 
  </tr> 
  <tr> 
   <td> コストラインの調査（budgetExplorerPlan）<br /> </td> 
   <td> コストラインの記述的分析。<br /> </td> 
   <td> nms:plan<br /> </td> 
  </tr> 
  <tr> 
   <td> コストラインの調査（budgetExplorerProgram）<br /> </td> 
   <td> コストラインの記述的分析。<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> 予算の概要（budget）<br /> </td> 
   <td> メインコスト、費用カテゴリおよび予算のスナップショット。<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
 </tbody> 
</table>

## シミュレーションに関するレポート {#reports-on-simulations}

シミュレーションに関するレポートは **nms:simulation** テーブル内のデータに関係します。

<table> 
 <tbody> 
  <tr> 
   <td> <strong>ラベルと内部名</strong><br /> </td> 
   <td> <strong>説明</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> シミュレーションの除外の詳細（dlvSimuLossesDetail）<br /> </td> 
   <td> 除外のすべての原因の詳細テーブル。<br /> </td> 
  </tr> 
  <tr> 
   <td> オファーのランキング別分類（offerSimulationRanking）<br /> </td> 
   <td> シミュレーションでのオファーの分類（ランキング別）。<br /> </td> 
  </tr> 
  <tr> 
   <td> シミュレーションの概要（dlvSimuLossesSummary）<br /> </td> 
   <td> シミュレーションの規模と除外条件の概要。<br /> </td> 
  </tr> 
  <tr> 
   <td> 重複統計情報（dlvSimuOverlapping）<br /> </td> 
   <td> 配信ターゲットの重複数。<br /> </td> 
  </tr> 
  <tr> 
   <td> シミュレーションによる除外の概要（dlvSimuLossesSimu）<br /> </td> 
   <td> シミュレーションによる除外のテーブル。<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Web アプリケーションに関するレポート {#reports-on-web-applications}

Web アプリケーションに関するレポートは **nms:WebApp** テーブル内のデータに関係します。

<table> 
 <tbody> 
  <tr> 
   <td> <strong>ラベルと内部名</strong><br /> </td> 
   <td> <strong>説明</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> ドキュメント（surveyDictionary）<br /> </td> 
   <td> 調査の構造の説明（調査マネージャーのアドオンに依存）。<br /> </td> 
  </tr> 
  <tr> 
   <td> メイン（surveyProperties）<br /> </td> 
   <td> 調査のプロパティ。<br /> </td> 
  </tr> 
  <tr> 
   <td> 回答の分類（surveyDistribution）<br /> </td> 
   <td> 質問に対する回答の分類。<br /> </td> 
  </tr> 
 </tbody> 
</table>

## その他の標準レポート {#other-ootb-reports}

次のレポートはビルトインで提供されています。 詳しくは、それぞれが関係する機能についてのドキュメントを参照してください。

<table> 
 <tbody> 
  <tr> 
   <td> <strong>ラベルと内部名</strong><br /> </td> 
   <td> <strong>説明</strong><br /> </td> 
   <td> <strong>スキーマ</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> オファー分析（offerAnalysis）<br /> </td> 
   <td> 日付別およびチャネル別のオファー分析（インタラクションのアドオンに依存）。<br /> </td> 
   <td> nms:offer<br /> </td> 
  </tr> 
  <tr> 
   <td> リマーケティングの効率（remarketingEffect）<br /> </td> 
   <td> リマーケティングの効率の測定。<br /> </td> 
   <td> nms:webEvent<br /> </td> 
  </tr> 
  <tr> 
   <td> ソーシャル見込み客の獲得履歴（socialVisitorStatistics）<br /> </td> 
   <td> X（旧 Twitter）および Facebook の見込み客獲得履歴（ソーシャルマーケティングのアドオンに依存）。<br /> </td> 
   <td> nms:visitor<br /> </td> 
  </tr> 
  <tr> 
   <td> 最近の提案トラッキング（recentPropositions）<br /> </td> 
   <td> リアルタイム提案トラッキング。<br /> </td> 
   <td> nms:propositionRcp<br /> </td> 
  </tr> 
 </tbody> 
</table>
