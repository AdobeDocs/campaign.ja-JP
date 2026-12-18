---
product: campaign
title: Campaign での受信ボックスレンダリング
description: メールのレンダリングを取り込み、専用レポートで使用可能にする方法を説明します。
feature: Inbox Rendering, Monitoring, Email Rendering
role: User
version: Campaign v8, Campaign Classic v7
exl-id: a3294e70-ac96-4e51-865f-b969624528ce
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: 2317b1ea-6db4-58c7-851f-717a69c0f5c0
    internal-label: Inbox Rendering
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: aef0b685-fc31-54d4-b831-a87fdb9d69de
    internal-label: Email Rendering
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '843'
ht-degree: 79%
---
# インボックスレンダリング{#inbox-rendering}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;受信トレイのレンダリングの使用方法、Litmus トークンの理解、受信トレイのレンダリングレポートの読み方を説明します。これにより、様々なweb クライアント、web メール、デバイスでメッセージが最適な方法で表示されることを確認できます。

>[!ENDSHADEBOX]

## 受信ボックスレンダリングについて {#about-inbox-rendering}

「**送信**」ボタンを押す前に、様々な web クライアント、web メールおよびデバイスで受信者へのメッセージの表示が最適化されていることを確認してください。

これを可能にするために、Adobe Campaign では、[Litmus](https://litmus.com/email-testing){target="_blank"} の Web ベースのメールテストソリューションを活用して、レンダリングをキャプチャし、専用のレポートで使用できるようにします。 これにより、異なるコンテキストで受信される可能性のある送信済みのメッセージをプレビューして、メジャーなデスクトップおよびアプリケーションの互換性を確認できます。

>[!CAUTION]
>インボックスレンダリングは、[繰り返し配信](../../automation/workflow/recurring-delivery.md)に対応していません。

Litmus は、多機能メール検証およびプレビューアプリケーションです。 メールコンテンツ作成者は、Gmail 受信トレイや Apple Mail クライアントなど、70 を超えるメールレンダラーでメッセージコンテンツをプレビューできます。

Adobe Campaign の「**受信ボックスレンダリング**」で使用できるモバイル、メッセージングおよび Web メールクライアントは、[Litmus の Web サイト](https://litmus.com/email-testing){target="_blank"}に記載されています（「**View all email clients**」をクリックしてください）。

>[!NOTE]
>
>受信ボックスレンダリングは、配信のパーソナライゼーションをテストするには必要ありません。 パーソナライゼーションは、**[!UICONTROL プレビュー]**&#x200B;および[配達確認](preview-and-proof.md#send-proofs)などの Adobe Campaign ツールで確認できます。

## Litmus トークンについて {#about-litmus-tokens}

Litmus はサードパーティのサービスなので、使用量ごとのクレジットモデルで機能します。 ユーザーが Litmus 機能を呼び出すたびに、クレジットが差し引かれます。

Adobe Campaign では、クレジットは、使用可能なレンダリングの数（トークンと呼ばれる）に対応しています。

>[!NOTE]
>
>使用可能な Litmus トークンの数は、購入した Campaign ライセンスによって異なります。 ライセンス契約を確認してください。

配信で&#x200B;**[!UICONTROL 受信ボックスレンダリング]**&#x200B;機能を使用して各レンダリングを生成するたびに、使用可能なトークンが 1 つずつ減ります。

>[!IMPORTANT]
>
>トークンは、受信ボックスレンダリングレポート全体ではなく、個々のレンダリングから成ります。つまり、
>
>* 受信ボックスレンダリングレポートが生成されるたびに、メッセージングクライアントあたり 1 つのトークンが差し引かれます（Outlook 2000 レンダリングに 1 トークン、Outlook 2010 レンダリングに 1 トークン、Apple Mail 9 レンダリングに 1 トークン、というようになります）。
>* 同じ配信について、受信ボックスレンダリングを再生成する場合、使用可能なトークンの数は、生成したレンダリングの数だけ再度減ります。
>

使用可能なトークンの残り数は、[受信ボックスレンダリングレポート](#inbox-rendering-report)に表示されます。

![月間パッケージのうち使用されたトークン数がハイライト表示された受信トレイのレンダリング結果レポート &#x200B;](assets/s_tn_inbox_rendering_tokens.png)

通常、受信ボックスレンダリング機能は、新しくデザインされたメールの HTML フレームワークをテストするために使用されます。 各レンダリングには、最大で約 70 トークンが必要です（通常テストされる環境の数による）。 ただし、場合によっては、配信を完全にテストするために、複数の受信ボックスレンダリングレポートが必要なことがあります。 そのため、複数の確認を完了するために、さらにトークンが必要になる可能性があります。

## 受信ボックスレンダリングレポートへのアクセス {#accessing-the-inbox-rendering-report}

メール配信を作成し、そのコンテンツとターゲット母集団を定義したら、以下の手順に従います。

配信の作成、設計、ターゲティングについて詳しくは、この[&#x200B; ページ &#x200B;](defining-the-email-content.md)を参照してください。


1. 配信の上部バーで、「**[!UICONTROL 受信ボックスレンダリング]**」ボタンをクリックします。

1. 「**[!UICONTROL 分析]**」を選択してキャプチャプロセスを開始します。

   ![配信ツールバーの「受信トレイのレンダリング」ボタンと、受信トレイのレンダリングダイアログの「分析」ボタン &#x200B;](assets/s_tn_inbox_rendering_button.png)

   配達確認が送信されます。 メール送信後数分で、その配達確認からレンダリングサムネールにアクセスできます。 プルーフの送信について詳しくは、[&#x200B; プルーフの送信](preview-and-proof.md#send-proofs)を参照してください。

1. 送信後、配達確認は配信リストに表示されます。 ダブルクリックします。

   ![送信後にメール配信のプルーフが選択された配信リスト &#x200B;](assets/s_tn_inbox_rendering_delivery_list.png)

1. 配達確認の「**受信ボックスレンダリング**」タブに移動します。

   ![&#x200B; プルーフの「受信トレイのレンダリング」タブ。レポートの概要とモバイルのセクションが表示されている](assets/s_tn_inbox_rendering_tab.png)

   受信ボックスレンダリングレポートが表示されます。

## 受信ボックスレンダリングレポート {#inbox-rendering-report}

このレポートには、受信者に表示される受信ボックスレンダリングが表示されます。 レンダリングは、ブラウザー、モバイルデバイス、メールアプリケーションなど、受信者がどの方法でメール配信を開くかによって異なります。

一番上のセクションには、受信済みメッセージ、不要なメッセージ（スパム）、未受信のメッセージ、または受信が保留されているメッセージの数の内訳が、色分けされたグラフで表示されます。

![受信トレイ、迷惑メール、未受信および受信待ち、未受信および待機非表示の円グラフ &#x200B;](assets/s_tn_inbox_rendering_summary.png){width="40%"}

グラフの上にマウスポインターを置くと、各色の詳細が表示されます。 リストの項目をクリックすると、グラフの対応するカテゴリの表示/非表示を切り替えることができます。

レポートの本文は、**[!UICONTROL モバイル]**、**[!UICONTROL デスクトップ]**、**[!UICONTROL Web]** メールの 3 つの部分に分かれています。 レポートを下へスクロールすると、これらの 3 つのカテゴリにグループ化されたすべてのレンダリングが表示されます。

受信トレイのレンダリングレポートの![Web メールのセクション。Web メールとブラウザーの組み合わせごとにカードが表示されている](assets/s_tn_inbox_rendering_report.png)

各レポートの詳細を表示するには、対応するカードをクリックします。 選択した受信方法のレンダリングが表示されます。

![Chrome上のGmailでのメールの詳細なレンダリングが、レポートでカードから開かれました](assets/s_tn_inbox_rendering_example.png)
