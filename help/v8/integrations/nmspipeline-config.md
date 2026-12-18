---
product: campaign
title: パイプラインオプション NmsPipeline_Config
description: パイプラインオプション NmsPipeline_Config
feature: Triggers
version: Campaign v8, Campaign Classic v7
audience: integrations
content-type: reference
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '416'
ht-degree: 90%
---

# パイプラインオプション NmsPipeline_Config {#nmspipeline_config}

>[!BEGINSHADEBOX]

**このページでは、** メッセージ名またはワイルドカードを使用してNmsPipeline_Config オプションを設定し、各トリガーに一意のコンシューマーパラメーターを割り当てて、メッセージのコピーを各インスタンスに配信する方法について説明します。

>[!ENDSHADEBOX]

認証が機能したら、[!DNL pipelined] でイベントを取得して処理できます。 Adobe Campaign で設定されたトリガーのみを処理し、他のトリガーは無視します。 トリガーは、事前に Analytics から生成され、パイプラインに追加されている必要があります。
また、名前に関係なく、すべてのトリガーを取得するように、ワイルドカードを使用して設定することもできます。

トリガーの設定は、**[!UICONTROL 管理]**／**[!UICONTROL Platform]**／**[!UICONTROL オプション]**&#x200B;でおこないます。 オプション名は **[!UICONTROL NmsPipeline_Config]** です。 データタイプは JSON 形式の「長いテキスト」です。

次の例では、2 つのトリガーを指定しています。

このテンプレートの JSON コードをオプション値に貼り付けます。 コメントは必ず削除してください。

```
{
    "topics": [ // list of "topics" that the pipelined is listening to.
        {
            "name": "triggers", // Name of the first topic: triggers.
            "consumer": "customer_dev", // Name of the instance that listens. 
            "triggers": [ // Array of triggers. 
                {
                    "name": "3e8a2ba7-fccc-49bb-bdac-33ee33cf02bf", // TriggerType ID from Analytics 
                    "jsConnector": "cus:triggers.js" // Javascript library holding the processing function.
                }, {
                    "name": "2da3fdff-13af-4c51-8ed0-05802a572e94", // Second TriggerType ID 
                    "jsConnector": "cus:triggers.js" // Can use the same JS for all.
                },
            ]
        }
    ]
}
```

次の 2 つ目の例では、すべてのトリガーを取得しています。

```
{
 "topics": [
    {
      "name": "triggers",
      "consumer":  "customer_dev",
      "triggers": [
        {
          "name": "*",
          "jsConnector": "cus:pipeline.js"
        }
      ]
    }
 ]
 }
```

>[!NOTE]
>
>Analytics インターフェイスでの特定のトリガー名に対する [!DNL Trigger] UID 値は、Triggers インターフェイスでは URL クエリー文字列パラメーターの一部として含まれます。 triggerType UID はパイプラインデータストリームで渡します。コードを pipeline.JS に記述して、トリガー UID をユーザーにわかりやすいラベルにマッピングし、pipelineEvents スキーマの Trigger Name 列に格納できます。

## コンシューマーパラメーター {#consumer-parameter}

パイプラインは、「サプライヤーとコンシューマー」モデルで機能します。 同じキューには多くのコンシューマーが存在する可能性があります。 メッセージは、個人消費者に対してのみ「消費」されます。 各消費者は、メッセージの独自の「コピー」を取得します。

「consumer」パラメーターは、インスタンスをこれらのコンシューマーの 1 つとして識別します。 これは、パイプラインを呼び出しているインスタンスの ID になります。 このパラメーターにはインスタンス名を入力できます。 パイプラインサービスは、各消費者が取得したメッセージを追跡します。 異なるインスタンスに異なるコンシューマーを使用することで、すべてのメッセージが各インスタンスに送信されます。

## パイプラインオプションの設定方法 {#configure-pipeline-option}

「triggers」配列内の Experience Cloud トリガーを追加または編集します。他の部分は編集しないでください。
この [web サイト](https://jsonlint.com/)を使用して、JSON が有効であることを確認してください。

* 「name」はトリガー ID です。 ワイルドカード「*」を指定すると、すべてのトリガーが取得されます。
* 「consumer」は、nlserver インスタンスを一意に識別する一意の文字列です。 通常は、インスタンス名自体を指定できます。 複数の環境（開発／ステージ／実稼動環境）の場合は、各インスタンスがメッセージのコピーを取得するように、環境ごとに一意になるようにしてください。
* [!DNL Pipelined] では、「aliases」トピックもサポートしています。

変更をおこなった後、[!DNL pipelined] を再起動します。
