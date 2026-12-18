---
product: campaign
title: 友達紹介用調査の作成
description: 友達紹介フォームを作成する手順を説明します
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: bd94c41a-813a-4ddb-a2bd-c3deab022482
TQID: 'https://experienceleague.adobe.com/n0qp8Q0p18fMbRYxAOu5Qj-0TCf8YgL5vF71F-ZGjbM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '867'
ht-degree: 70%
---
# ユースケース：リファラルフォームの作成{#use-case-creating-a-refer-a-friend-form}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;紹介ブロックを使用してWeb フォームを作成する方法を説明します。スクリプト内の紹介者に紹介者をリンクし、受信者がメール アドレスで友人を紹介できるように、紹介者にメッセージを配信します。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>調査は、[Campaign FFDA デプロイメント &#x200B;](../../architecture/enterprise-deployment.md)では利用できません。



この例では、データベースの受信者に競合他社を紹介します。 Web フォームには、回答を入力するセクションを用意し、別のセクションで、メールアドレスを入力することで友達を紹介します。

![識別エリア、ランダムな質問を含むクイズエリア、友人を紹介する招待エリアを含むコンペティションフォーム &#x200B;](assets/s_ncs_admin_survey_viral_sample_0.png)

識別ブロックおよび競合他社ブロックは、前に説明した手順で作成されます。

紹介ブロックを設定および作成するには、次の手順に従います。

1. 次に示すように、質問および友達の連絡先情報を入力するフィールドを備えた競合他社 Web フォームを作成します。

   ![識別、ゲーム、友人連絡先フィールドを含む紹介セクションを含む競合フォーム構造](assets/s_ncs_admin_survey_viral_sample_2.png)

   「**メッセージ**」フィールドを使用して、被紹介者にメッセージを入力できます。 また、紹介者は、**姓**、**名**&#x200B;およびメール&#x200B;**を入力する必要があります。**

   フィールドに入力された情報は、訪問者テーブルと呼ばれる特定のテーブルに格納されます。

   >[!NOTE]
   >
   >受信者から同意が得られない限り、データベースにそれらの情報と受信者を格納できません。 バイラルマーケティングキャンペーン用に設計された&#x200B;**訪問者**&#x200B;テーブル（**nms:visitor**）に一時的に格納されます。 このテーブルは、**クレンジング**&#x200B;操作によって、定期的にパージされます。
   >
   >この例では、受信者をターゲットにして、紹介者に勧められた競合他社になるよう提案します。 ただし、このメッセージでは、情報サービスのいずれかの購読もオファーします。 購読する場合、データベースに格納できます。

   ![友だちを参照セクションで「姓」フィールドが選択されたフォーム構造](assets/s_ncs_admin_survey_viral_sample_5.png)

   被紹介者に関係するフィールドのコンテンツは、プロファイル作成スクリプトおよび被紹介者に送信されるメッセージで使用されます。

1. 最初に、紹介者を被初回者にリンクするスクリプトを作成します。

   スクリプトには、次の命令が含まれます。

   ![参照者情報スクリプトボックスが開いているフォームダイアグラム。訪問者ID、転送URL、およびリファラーフィールドを設定します](assets/s_ncs_admin_survey_viral_sample_4.png)

   ```javascript
   ctx.recipient.visitor.@id = xtk.session.GetNewIds(1)
   ctx.recipient.visitor.@forwardUrl = "APP5"
   ctx.recipient.visitor.@referrerEmail = ctx.recipient.@email
   ctx.recipient.visitor.@referrerFirstName = ctx.recipient.@firstName
   ctx.recipient.visitor.@referrerLastName = ctx.recipient.@lastName
   ```

   ページの識別ブロックに入力された姓、名およびメールアドレスは、紹介者の姓、名およびメールアドレスとして識別されます。 これらのフィールドは、被紹介者に送信されるメッセージの本文に再挿入されます。

   APP5 の値は、Web フォームの内部名に一致します。この情報により、被紹介者の生成元を調べることができます。つまり、作成された被紹介者に基づいて訪問者と Web フォームをリンクします。

1. ストレージボックスを使用すると、情報を収集してデータベースに保存できます。

   ![審判を保存する調整オプションで訪問者要素が選択されたストレージ ボックス ダイアログ &#x200B;](assets/s_ncs_admin_survey_viral_sample_4b.png)

1. 次に、手順 1 で作成した情報サービスにリンクされた配信テンプレートを作成します。 情報サービスの「**[!UICONTROL シナリオを選択]**」フィールドで選択されます。

   紹介オファーメッセージを作成するために使用される配信テンプレートには、次の情報が含まれます。

   ![&#x200B; パーソナライゼーションフィールドを使用する件名とHTML コンテンツを持つフレンド配信テンプレートを招待](assets/s_ncs_admin_survey_viral_sample_7.png)

   このテンプレートには、次のような特徴があります。

   * ターゲットマッピングとして訪問者テーブルを選択します。

     配信のターゲットマッピングとして選択された訪問者（nms:visitor）との![Select ターゲットダイアログ &#x200B;](assets/s_ncs_admin_survey_viral_sample_7b.png)

   * 被紹介者の連絡先情報および紹介者に関する情報は、訪問者テーブルから取得されます。 パーソナライゼーションボタンを使用して挿入されます。

     配信コンテンツの![Personalization メニュー、訪問者サブメニューリストの姓、名、電子メールおよびリファラーフィールド &#x200B;](assets/s_ncs_admin_survey_viral_sample_7a.png)

   * このテンプレートには、競合他社フォームへのリンクと、被紹介者がニュースレターを購読するための購読リンクが含まれます。

     購読リンクは、パーソナライゼーションブロックを使用して挿入されます。 デフォルトでは、プロファイルは&#x200B;**ニュースレター**&#x200B;サービスを購読できます。 このパーソナライゼーションブロックは、受信者を別のサービスに登録するなど、ニーズに合わせて変更できます。

   * 内部名（ここでは「referrer（紹介者）」）は、次に示すように、メッセージ配信スクリプトで使用されます。

   >[!NOTE]
   >
   >配信テンプレートについて詳しくは、[Campaign v8 ドキュメント](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/create-templates.html?lang=ja){target="_blank"}を参照してください。

1. 購読メッセージを配信するための 2 番目のスクリプトを作成します。

   ![&#x200B; スクリプトボックス紹介者のストレージとメッセージ送信、紹介者への紹介電子メール通知をキューに入れるコード &#x200B;](assets/s_ncs_admin_survey_viral_sample_7c.png)

   ```javascript
   // Updtate visitor to have a link to the referrer recipient
   ctx.recipient.visitor.@referrerId = ctx.recipient.@id
   ctx.recipient.visitor.@xtkschema = "nms:visitor"
   ctx.recipient.visitor.@_operation = "update" 
   ctx.recipient.visitor.@_key = "@id" 
   xtk.session.Write(ctx.recipient.visitor)
   
   // Send email to friend
   nms.delivery.QueueNotification("referrer",
   <delivery>
   <targets>
     <deliveryTarget>
       <targetPart type='query' exclusion='false' ignoreDeleteStatus='false'>
         <where>
           <condition expr={'@id IN ('+ ctx.recipient.visitor.@id +')' }/>
         </where>
       </targetPart>
      </deliveryTarget>
     </targets>
    </delivery>)
   ```

1. 競合他社フォームをパブリッシュして、初期のターゲットである受信者に招待状を送付します。 受信者の誰かが友達を招待したら、**紹介オファー**&#x200B;テンプレートに基づいた配信が作成されます。

   ![友達を招待セクションを含む完了したクイズ ページと、進行中の配信を示す配信リスト &#x200B;](assets/s_ncs_admin_survey_viral_sample_8.png)

   被紹介者が&#x200B;**[!UICONTROL 管理／訪問者ノード]**&#x200B;にある訪問者フォルダーに追加されます。

   ![訪問者フォルダーにレフリーが一覧表示され、訪問者の「一般」タブに名前、メール、リファラーが表示されている](assets/s_ncs_admin_survey_viral_sample_9.png)

   被紹介者のプロファイルには、紹介者によって入力された情報が含まれます。 被紹介者のプロファイルは、フォームスクリプトに入力された設定に基づいて格納されます。 被紹介者がニュースレターを購読することに決めると、受信者テーブルに保存されます。
