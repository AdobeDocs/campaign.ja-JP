---
product: campaign
title: A/B テストの基本を学ぶ
description: Campaign での A/B テストについて詳しく説明します。
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: ae046ef6-d850-4222-b82c-8ef5b3da7037
TQID: 'https://experienceleague.adobe.com/uqiRMLevklMVBiKDSdSy0309jsIBRr05w3mBgOF-RE8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 22d1f1c0d684951999f8f49772629c0e9afceca2
workflow-type: tm+mt
source-wordcount: '353'
ht-degree: 91%
---
# A/B テストの基本を学ぶ {#get-started-a-b-testing}


A/B テストを使用すると、複数のバージョンを相互に比較して、ターゲット母集団に最も大きな影響を与える配信を識別できます。

それには、まず配信の複数のバリエーションを定義する必要があります。 選択した条件（開封数、スパム苦情数、特定のリンクのクリック数など）に応じて、どのバリエーションのパフォーマンスが良いかを判断するために、各バリエーションが母集団サンプルに送られます。

次の例では、配信ターゲットが 2 つのグループに分割され、それぞれがターゲット母集団の 50％に相当します。 各グループは、2 つの異なるプロモーションオファーを持つ 2 つのバージョンの配信を受け取ります。 配信の送信後、販促用オファーのクリック数に基づいて、バージョン A の方が良いパフォーマンスが得られたと結論付けられます。

![](assets/a-b-testing-schema.png)

Campaignでは、A/B テストはワークフローを通じて実装されます。ここでは、ターゲットとなる母集団と、各バリアントを受け取るグループを指定します（[A/B テストの設定](configuring-a-b-testing.md)を参照）。

主な手順は次のとおりです。

1. 目的の母集団を&#x200B;**ターゲット**&#x200B;にします。
1. 配信のバリエーションをテストするサブセットに&#x200B;**母集団を分割**&#x200B;します。

   例えば、あるバージョンの配信をターゲット母集団の一部に、別のバージョンをその他の母集団に送信できます。 これにより、通常顧客に送信される配信とは異なる、新しいバージョンの配信をテストできます。 また、ターゲット母集団を 3 つのグループに分割して、1 つの配信の 3 つの異なるバージョンを送信することもできます。

1. 各サブセットに対応する&#x200B;**複数のバージョンの配信を作成**&#x200B;します。 テストするバリエーションは、件名、メッセージの内容、送信者名などです。
1. ワークフローを開始したあと、**配信ログ**&#x200B;を使用して、各バリアントでサブセットの動作を分析します。

>[!NOTE]
>
>また、ワークフローを使用すると、プロセスの自動化が可能です。より良いパフォーマンスを示した配信バリアントを自動的に識別して、その他の母集団に送信できます。 詳しくは、この専用の[ユースケース](a-b-testing-use-case.md)を参照してください。
