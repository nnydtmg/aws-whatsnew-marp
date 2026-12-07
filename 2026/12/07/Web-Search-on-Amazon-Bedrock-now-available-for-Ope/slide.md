---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon BedrockのWeb Searchがbedrock-runtimeのOpenAI GPTで利用可能に

Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint

**What's New** | 2026-12-07T15:11:00

---

## 概要

- Amazon BedrockのWeb Searchがbedrock-runtimeエンドポイントのOpenAI GPTモデルで利用可能になり、エンドポイントを切り替えずにWebグラウンディングを追加できるようになりました。
- データレジデンシーを維持したセキュアな検索とクロスリージョン推論に対応しております。

---

## 前提・背景

### 関連する最近の動向

- **Amazon Bedrock launches Web Search for OpenAI GPT models**
  [詳細](https://aws-news.com/article/2026-08-04-amazon-bedrock-launches-web-search-for-openai-gpt-models)

- **Web Search - Amazon Bedrock**
  [詳細](https://docs.aws.amazon.com/bedrock/latest/userguide/web-search.html)

- **Introducing Web Search on Amazon Bedrock for foundation model grounding**
  [詳細](https://aws.amazon....

---

## 変更内容・新機能

新機能は、Amazon BedrockのWeb Searchがbedrock-runtimeエンドポイント上のOpenAI GPTフロンティアモデルで利用可能になったことです。エンドポイントを切り替えることなくWebグラウンディングを追加でき、クロスリージョン推論でスループットを向上させられます。Web検索はAWS内で実行され、データレジデンシーを維持し、セマンティックスニペットと引用を返します。このアップデートは、bedrock-runtimeでOpenAI GPTモデルを運用し、セキュアなWeb検索機能を求めるアプリケーション開発者に適しております。Today, Web Search on Amazon Bedrock is available on the bedrock-runtime endpoint for all OpenAI GPT frontier models supported on Bedrock. Web Search on Amazon Bedrock already works with the bedrock-mantle endpoint. You c

---

## 効果・メリット

- 新機能は、Amazon BedrockのWeb Searchがbedrock-runtimeエンドポイント上のOpenAI GPTフロンティアモデルで利用可能になったことです。
- エンドポイントを切り替えることなくWebグラウンディングを追加でき、クロスリージョン推論でスループットを向上させられます。
- Web検索はAWS内で実行され、データレジデンシーを維持し、セマンティックスニペットと引用を返します。
- このアップデートは、bedrock-runtimeでOpenAI GPTモデルを運用し、セキュアなWeb検索機能を求めるアプリケーション開発者に適しております。
- Today, Web Search on Amazon Bedrock is available on the bedrock-runtime endpoint for all OpenAI GPT fronti

---

## まとめ

- Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/)

### 関連情報

- [Amazon Bedrock launches Web Search for OpenAI GPT models](https://aws-news.com/article/2026-08-04-amazon-bedrock-launches-web-search-for-openai-gpt-models)
- [Web Search - Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/web-search.html)
- [Introducing Web Search on Amazon Bedrock for foundation model grounding](https://aws.amazon.com/blogs/machine-learning/introducing-web-search-on-amazon-bedrock-for-foundation-model-grounding)
- [Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/)