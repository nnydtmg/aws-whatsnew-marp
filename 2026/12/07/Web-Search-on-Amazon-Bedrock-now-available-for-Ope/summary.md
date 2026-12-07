# Amazon BedrockのWeb Searchがbedrock-runtimeのOpenAI GPTで利用可能に

Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint

**カテゴリ:** What's New
**公開日:** 2026-12-07T15:11:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/)

このページでは、AWS What's Newで発表された「Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon BedrockのWeb Searchがbedrock-runtimeエンドポイントのOpenAI GPTモデルで利用可能になり、エンドポイントを切り替えずにWebグラウンディングを追加できるようになりました。データレジデンシーを維持したセキュアな検索とクロスリージョン推論に対応しております。

## このアップデートで何が変わったか

新機能は、Amazon BedrockのWeb Searchがbedrock-runtimeエンドポイント上のOpenAI GPTフロンティアモデルで利用可能になったことです。エンドポイントを切り替えることなくWebグラウンディングを追加でき、クロスリージョン推論でスループットを向上させられます。Web検索はAWS内で実行され、データレジデンシーを維持し、セマンティックスニペットと引用を返します。このアップデートは、bedrock-runtimeでOpenAI GPTモデルを運用し、セキュアなWeb検索機能を求めるアプリケーション開発者に適しております。Today, Web Search on Amazon Bedrock is available on the bedrock-runtime endpoint for all OpenAI GPT frontier models supported on Bedrock. Web Search on Amazon Bedrock already works with the bedrock-mantle endpoint. You c

## 対象ユーザー

新機能は、Amazon BedrockのWeb Searchがbedrock-runtimeエンドポイント上のOpenAI GPTフロンティアモデルで利用可能になったことです。エンドポイントを切り替えることなくWebグラウンディングを追加でき、クロスリージョン推論でスループットを向上させられます。Web検索はAWS内で実行され、データレジデンシーを維持し、セマンティックスニペットと引用を返します。このアップデートは、bedrock-runtimeでOpenAI GPTモデルを運用し、セキュアなWeb検索機能を求めるアプリケーション開発者に適しております。Today, Web Search on

## 詳細

新機能は、Amazon BedrockのWeb Searchがbedrock-runtimeエンドポイント上のOpenAI GPTフロンティアモデルで利用可能になったことです。エンドポイントを切り替えることなくWebグラウンディングを追加でき、クロスリージョン推論でスループットを向上させられます。Web検索はAWS内で実行され、データレジデンシーを維持し、セマンティックスニペットと引用を返します。このアップデートは、bedrock-runtimeでOpenAI GPTモデルを運用し、セキュアなWeb検索機能を求めるアプリケーション開発者に適しております。Today, Web Search on Amazon Bedrock is available on the bedrock-runtime endpoint for all OpenAI GPT frontier models supported on Bedrock. Web Search on Amazon Bedrock already works with the bedrock-mantle endpoint. You can now add web grounding to applications you run on bedrock-runtime, without switching endpoints, and use it with cross-Region inference to route requests across AWS Regions for higher throughput. Web Search is a built-in, server-side tool that performs web search entirely within AWS, maintaining data residency within your secured AWS environment with zero data egress. It includes domain filtering and user location, and supports English, Spanish, French, German, Italian, and Japanese. Web Search combines an Amazon-operated web index of tens of billions of continually refreshed documents with a knowledge graph of verified facts. It returns semantic snippets instead of raw pages, so results fit efficiently in the model's context window with low latency. With one tool added to your OpenAI Responses API request, Bedrock handles the search server-side and returns a grounded response with citations. Web Search on bedrock-runtime is generally available today from IAD, PDX, and CMH through US and Global cross-Region inference profiles. Authorization, tool invocation, and AWS CloudTrail logging stay in your source Region. Model inference runs in a Region that your selected inference profile allows.

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/)