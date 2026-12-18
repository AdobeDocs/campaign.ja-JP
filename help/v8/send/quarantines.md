---
title: Campaign での強制隔離の管理
description: Adobe Campaign での強制隔離の管理について
feature: Profiles, Monitoring
role: User, Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 220b7a88-bd42-494b-b55b-b827b4971c9e
TQID: 'https://experienceleague.adobe.com/Qn4CWccz3NcanKq9l-Awt0N9JiVzWoyPMxhqs9TrOVA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1520'
ht-degree: 61%
---
# 強制隔離 {#quarantine-management}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;強制隔離がWebブロックリストと異なる理由、電子メール、電話、デバイスが強制隔離される理由、およびインターネット アクセス プロバイダーによって強制隔離されたアドレスにアクセスして削除する方法について説明します。

>[!ENDSHADEBOX]

Adobe Campaign は、オンラインチャネル（メール、SMS、プッシュ通知）の強制隔離されたアドレスのリストを管理します。 一部のインターネットアクセスプロバイダーは、無効なアドレスの割合が高すぎる場合、メールを自動的にスパムと見なします。 したがって、検疫により、これらのプロバイダーによってブロックリストに加えるに追加されるのを避けることができます。 また、強制隔離は、誤りのある電話番号を配信から除外することで、SMS の送信コスト削減にも貢献します。

アドレスまたは電話番号が強制隔離されると、受信者は配信分析時にターゲットから除外されます。マーケティングメッセージ（自動ワークフローメールを含む）を、これらの連絡先に送信することはできません。 強制隔離されたアドレスがリストにも存在する場合、それらのリストに送信する際に除外されます。 例えば、メールボックスの容量が超過した場合、アドレスが存在しない場合、またはメールサーバーが使用できない場合などに、メールアドレスを強制隔離できます。

<!--For more on best practices to secure and optimize your deliveries, refer to [this page](../start/delivery-best-practices.md).-->

## 強制隔離とブロックリスト

**強制隔離**&#x200B;は、**住所**、**電話番号**、または&#x200B;**デバイストークン**&#x200B;にのみ適用され、プロファイル自体には適用されません。 例えば、メールアドレスが強制隔離されているプロファイルは、プロファイルを更新して新しいアドレスを入力できるので、再び配信アクションのターゲットになる可能性があります。 同様に、2 つのプロファイルの電話番号が同じ場合、その番号が強制隔離されると、両方のプロファイルが影響を受けます。 強制隔離されたアドレスまたは電話番号は、[除外ログ](#delivery-quarantines)（配信の場合）または[強制隔離リスト](#non-deliverable-bounces)（プラットフォーム全体の場合）に表示されます。

>[!NOTE]
>
>受信者がメッセージをスパムとして報告したり、「STOP」などのキーワードを使用して SMS メッセージに返信したりすると、受信者のアドレスまたは電話番号は&#x200B;**[!UICONTROL ブロックリスト登録済み]**&#x200B;として強制隔離されます。 それに応じてプロファイルも更新されます。

一方、**プロファイル**&#x200B;は、特定のチャネルに対する購読解除（オプトアウト）後など、**個のブロックリスト**&#x200B;に存在する可能性があります。これは、これらのプロファイルが配信のターゲットではなくなったことを意味します。 結果として、メールチャネルのブロックリストのプロファイルに 2 つのメールアドレスがある場合、両方のアドレスが配信から除外されます。 プロファイルが 1 つ以上のチャネルのブロックリストに含まれているかどうかは、プロファイルの「**[!UICONTROL 一般]**」タブの「**[!UICONTROL 今後の連絡は不要]**」セクションで確認できます。 [詳細情報](../audiences/view-profiles.md)

>[!NOTE]
>
>[&quot;mailto&quot; List-Unsubscribe メソッド &#x200B;](https://experienceleague.adobe.com/ja/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations#mailto-list-unsubscribe){target="_blank"}を介した購読解除された受信者は、強制隔離に送信されません。 配信にサービスが定義されていない場合、配信に関連付けられている[&#x200B; サービス &#x200B;](../start/subscriptions.md)から購読を解除されるか、または配信にサービスが定義されていない場合はメールブロックリスト（プロファイルの&#x200B;**[!UICONTROL もう連絡先]** セクションに表示）に送信されます。

<!--For the mobile app channel, device tokens are quarantined.-->

## メール、電話、デバイスが強制隔離に送信される理由 {#quarantine-reason}

Adobe Campaign では、配信エラーのタイプと理由に応じて強制隔離を管理します。 これらは、エラーメッセージの修飾中に割り当てられます。 配信エラーの管理について詳しくは、[このページ](delivery-failures.md)を参照してください。

次の2種類のエラーをキャプチャできます。

* **ハードエラー**：メールアドレス、電話番号、またはデバイスがただちに強制隔離されます。
* **ソフトエラー**：ソフトエラーは、エラーカウンターを増分し、メール、電話番号、デバイストークンを強制隔離する可能性があります。 Campaign が[再試行](delivery-failures.md#retries)を実行します。エラーカウンターが制限しきい値に達すると、アドレス、電話番号、またはデバイストークンが強制隔離されます。 [詳細情報](delivery-failures.md#retries)。

強制隔離されたアドレスのリストの「**[!UICONTROL エラー理由]**」フィールドには、選択されたアドレスが強制隔離された理由が示されます。 [詳細情報](#non-deliverable-bounces)。


利用者が電子メールをスパムと認定した場合、そのメッセージはAdobeが管理するテクニカルメールボックスに自動的にリダイレクトされます。 さらに、そのメールアドレスは自動的に強制隔離され、ステータスが「**[!UICONTROL ブロックリスト登録済み]**」となります。 このステータスはアドレスのみに適用されます。プロファイルはブロックリストに登録されていないので、ユーザーは引き続き SMS メッセージやプッシュ通知を受信します。 フィードバックループについて詳しくは、[配信のベストプラクティスガイド](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/transition-process/infrastructure.html?lang=ja#feedback-loops){target="_blank"}を参照してください。

>[!NOTE]
>
>Adobe Campaign の強制隔離では、大文字と小文字を区別します。 後から再度ターゲットされることのないよう、メールアドレスは必ず小文字でインポートしてください。

## ソフトエラー管理 {#soft-error-management}

ハードエラーとは対照的に、ソフトエラーはメールアドレスをすぐに強制隔離に送信するのではなく、エラーカウンターを増分します。 エラーカウンターが上限しきい値に達すると、アドレスは強制隔離されます。 再試行とエラータイプについて詳しくは、[配信エラーについて](delivery-failures.md)を参照してください。

最後に重大なエラーが発生したのが 10 日以上前の場合、エラーカウンターが再初期化されます。 次に、アドレスのステータスが&#x200B;**[!UICONTROL 有効]**&#x200B;に変更され、**[!UICONTROL データベース クリーンアップ]** ワークフローによって強制隔離のリストから削除されます。 [技術的なワークフローについて詳しく見る](../config/workflows.md)。

## 強制隔離されたアドレスへのアクセス {#access-quarantined-addresses}

強制隔離されたアドレスは、特定の配信先またはプラットフォーム全体について表示できます。

### 配信の強制隔離{#delivery-quarantines}

強制隔離されたアドレスは、配信ダッシュボードの配信ログの配信準備フェーズにリストされます。

配信ごとに、**[!UICONTROL 配信の概要]**&#x200B;レポートを確認することもできます。このレポートには、配信ターゲット内の強制隔離中のアドレス数が表示され、次のように表示されます。

* 配信分析時に強制隔離されたアドレス数
* 配信アクション後に強制隔離されたアドレス数

配信レポートについて詳しくは、[Adobe Campaign レポートツールの基本を学ぶ](../reporting/gs-reporting.md)を参照してください。

### 配信不能アドレスとバウンスアドレス{#non-deliverable-bounces}

Campaign 管理者は&#x200B;**プラットフォーム全体に対して**&#x200B;強制隔離されたアドレスのリストを表示するために、**[!UICONTROL 管理／キャンペーン管理／配信不能件数の管理／配信不能件数およびアドレス]**&#x200B;を参照できます。 このセクションには、**メール**、**SMS** および&#x200B;**プッシュ通知**&#x200B;チャネルの強制隔離された要素のリストが表示されます。

![強制隔離ステータス、エラーの理由、エラーテキスト、配信アクションを含む強制隔離されたアドレスレコード &#x200B;](assets/tech-quarantine.png)

>[!NOTE]
>
>検疫の数は時間とともに増加します。 例えば、メールアドレスの寿命が 3 年と考えられ、受信者テーブルが毎年 50％増加する場合、強制隔離の増加は次のように計算できます。
>
>1 年目の終了時：(1&#42;0.33)/(1+0.5)=22%。
>
>2 年目の終了時：((1.22&#42;0.33)+0.33)/(1.5+0.75)=32.5%。

さらに、このホームページの&#x200B;**レポート** セクションから入手できる&#x200B;**[!UICONTROL 配信不能件数とバウンス]**&#x200B;の組み込みレポートには、強制隔離のアドレス、発生したエラーの種類、ドメイン別のエラー分類に関する情報が表示されます。 特定の配信のデータをフィルターしたり、必要に応じてこのレポートをカスタマイズしたりできます。

バウンスアドレスについて詳しくは、[配信品質のベストプラクティスガイド &#x200B;](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/metrics-for-deliverability/bounces.html?lang=ja){target="_blank"}を参照してください。

### 強制隔離されたメールアドレス {#quarantined-recipient}

あらゆる受信者のメールアドレスのステータスを調べることができます。

そのためには、受信者のプロファイルを選択し、「**[!UICONTROL 配信]**」タブをクリックします。 その受信者に対するすべての配信について、アドレスが失敗したか、分析中に強制隔離されたかなどを確認できます。

各フォルダーについて、以下のように、**[!UICONTROL 強制隔離されたメールアドレス]**&#x200B;ビルトインのフィルターを使用して、メールアドレスが強制隔離されている受信者のみを表示できます。

![強制隔離された電子メールアドレスの組み込みフィルターがハイライト表示された受信者リストフィルターメニュー](assets/quarantine-filter.png)


## 強制隔離アドレスを削除 {#remove-a-quarantined-address}

### 自動更新 {#unquarantine-auto}

特定の条件に一致するアドレスは、**[!UICONTROL データベースクリーンアップ]**&#x200B;ビルトインのワークフローによって強制隔離リストから自動的に削除されます。

次の場合、アドレスは強制隔離リストから自動的に削除されます。

* 「**[!UICONTROL エラーあり]**」ステータスのアドレスは、配信が正常に完了すると、強制隔離リストから削除されます。
* 「**[!UICONTROL エラーあり]**」ステータスのアドレスは、最後のソフトバウンスが 10 日以上前に発生した場合に、強制隔離リストから削除されます。 ソフトエラー管理について詳しくは、[&#x200B; ソフトエラー管理](#soft-error-management)を参照してください。
* 「**[!UICONTROL エラーあり]**」ステータスのアドレスで、**[!UICONTROL メールボックス容量超過]**&#x200B;エラーでバウンスしたアドレスは、30 日後に強制隔離リストから削除されます。

その後、ステータスは「**[!UICONTROL 有効]**」に変わります。

>[!CAUTION]
>
>アドレスが&#x200B;**[!UICONTROL 強制隔離中]**&#x200B;または「**[!UICONTROL ブロックリスト登録済み]**」のステータスの受信者は、メールを受信した場合でも削除されません。

### 手動更新 {#unquarantine-manual}

また、強制隔離リストからアドレスを手動で削除することもできます。 強制隔離からアドレスを手動で削除するには、ステータスを&#x200B;**[!UICONTROL 管理/キャンペーン管理/配信不能管理/配信不能件数とアドレス]** ノードの&#x200B;**[!UICONTROL 有効]**&#x200B;に変更します。

![&#x200B; ステータス ドロップダウンリストが開き、有効なステータスが選択されたアドレス レコードが強制隔離から削除されます](assets/tech-quarantine-status.png)

### 一括更新 {#unquarantine-bulk}

受信者に電子メールを正常に配信できないため、電子メールがバウンスとして誤ってマークされるISPの停止など、特定の状況では、強制隔離リストの一括更新を実行する必要がある場合があります。

一括更新を実行するには：

1. ワークフローを作成し、強制隔離テーブル （**[!UICONTROL nms:address]**）にクエリを追加して、影響を受ける受信者をフィルタリングします
2. クエリ条件を使用して、隔離しないアドレスを特定します。次に例を示します。
   * **電子メールドメイン （@domain）**&#x200B;が影響を受けるISP ドメインと等しい
   * **停止の期間内にステータス （@lastModified）**&#x200B;を更新
   * **ステータス （@status）**&#x200B;が強制隔離ステータスに等しい
3. **[!UICONTROL データの更新]** アクティビティを追加して、アドレスのステータスを&#x200B;**[!UICONTROL 有効]**&#x200B;に設定します

その後、アドレスは&#x200B;**[!UICONTROL データベースクリーンアップ]** ワークフローによって自動的に強制隔離リストから削除され、今後の配信に含めることができます。

## 関連トピック

* [配信エラーについて](delivery-failures.md) – 様々な種類の配信エラーと、Campaignによるバウンスの処理方法について説明します
* [配信を監視](delivery-dashboard.md) – 配信ログにアクセスし、配信パフォーマンスを監視します
* [配信のベストプラクティス &#x200B;](../start/delivery-best-practices.md) – 配信品質を維持し、強制隔離を回避するためのベストプラクティス

