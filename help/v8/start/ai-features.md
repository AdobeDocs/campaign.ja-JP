---
title: AIを活用する
description: Adobe CoworkerとCampaign MCP サーバーを使用して、Adobe Campaign v8 インスタンスを自然言語で探索、構築、モニターする方法について説明します
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
hide: true
exl-id: 8d7645bf-1896-4175-b42a-b9ee9a159cc9
version: Campaign v8
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 06ccaba3943f1d60fe27b2000d45bee19e5c0372
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---
# AIを活用する {#ai-features}

>[!BEGINSHADEBOX]

**このページでは、** AdobeがAdobe Campaign v8でどのように機能するかを説明し、そのスキル、プロンプト、ガードレールについて詳しく説明します。

>[!ENDSHADEBOX]

Adobe Campaign v8は、Campaign MCP サーバーを介してAdobe Coworkerに接続します。 クエリを作成したり、フォルダーを参照したりしながら、必要な作業を日常言語で記述します。 同僚は、実際のCampaign オブジェクトを検索、作成、確認、レポートし、何かを変更する前に承認を求めます。

>[!AVAILABILITY]
>
>共同作業者のスキルは、**Adobe Campaign v8**&#x200B;でのみ使用できます。 Campaign Classic v7およびCampaign Standardはサポートされていません。

## Cowakerについて {#about-cx-coworker}

Adobe Workfrontは、Adobeの会話型エクスペリエンスとビジネスアプリケーションを統合して業務の効率化を図り、Adobeのアプリケーション全体で顧客体験とマーケティングワークフローを自動化するのに役立ちます。 手作業による設定ステップを一度に実行する代わりに、ビジネス目標を自然言語で記述し、作業の計画、実行、検証を実施します。

## 仕組み {#how-it-works}

Campaign MCP サーバーは、Coworkerを直接Adobe Campaign v8 インスタンスに接続します。

1. 質問したり、日常言語でタスクを説明したりします。
1. CoworkerはCampaign MCP サーバーにリクエストを送信し、それを安全なCampaign アクションに変換します。
1. Campaign MCP サーバーは、Campaign v8 インスタンスでこれらのアクションを実行し、結果をCoworkerに返します。

AdobeへのログインとCampaignの権限を持つ独自のインスタンスで実行できます。

## Campaign v8の共同作業スキル {#cx-coworker-skills}

Adobe Campaign v8では、Coworkerは、キャンペーン、ワークフロー、配信の発見、ワークフローの構築と監視、配信の作成と更新、アセットの管理、パフォーマンスレポートの取得、データモデルの探索を行うスキルを提供します。 [Campaign v8](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}のすべての共同作業者のスキルを表示します。


## 同僚にアクセス {#access-coworker}

Coworkerは、Campaign Web ユーザーインターフェイスからAdobe Campaign v8で使用できます。 Campaign クライアントコンソールでは使用できません。 2つの方法でアクセスできます。

* **Campaign Webで直接：** Campaign Webの上部バーにある&#x200B;**[!UICONTROL 同僚に質問]** アイコンをクリックします。 Coworkerはインターフェイスの右側にあるパネルで開くので、作業中のページを離れることなく質問することができます。
* **Coworker アプリケーションで：** Adobe CX Enterpriseの&#x200B;**[!UICONTROL クイックアクセス]** セクションまたはアプリケーションメニューからCoworkerを開きます。 「同僚」は、会話の履歴、アーティファクト、カスタマイズが表示された、ページ全体のエクスペリエンスとして開きます。

どちらのオプションでも、同じCampaign v8 スキルにアクセスできます。 詳しい手順、スクリーンショット、2つのオプションの比較については、[Campaign Web](https://experienceleague.adobe.com/en/docs/campaign-web/v8/start/ai-features#access-coworker){target="_blank"}でのAIの操作を参照してください。

## 詳細情報 {#learn-more}

* [Campaign WebでのAIの操作](https://experienceleague.adobe.com/en/docs/campaign-web/v8/start/ai-features){target="_blank"} — Coworkerへのアクセス方法、詳細なスキル、推奨プロンプト、ガードレール、FAQ。
* [Coworker Chatの使用例：Campaign v8](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} – すべてのCampaign v8 スキル、その背後にあるツール、サンプルプロンプト。
* [同僚チャットの基本](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/ui-guide){target="_blank"} – 同僚チャットにアクセスして移動する方法、および各エクスペリエンスが利用できる場所。
