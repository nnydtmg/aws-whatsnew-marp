---
marp: true
theme: aws-whatsnew
paginate: true
---

# Amazon Bedrock Guardrailsがステートフルガードレールのゲートプレビューを発表

Amazon Bedrock Guardrails announces stateful guardrails in gated preview

**What's New** | 2026-11-29T17:00:00

---

## 概要

- Amazon Bedrock Guardrailsは、セッション履歴を考慮して評価するステートフルガードレールのゲートプレビューを開始いたしました。
- 本機能は、マルチターンのチャットアシスタントやAIエージェントを運用し、プロンプト攻撃とセキュリティ脅威を検知したいお客様に適しております。

---

## 変更内容・新機能

Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application's system prompt and the relevant session history, not only the current message. Your application sends its system prompt and the earlier turns. Amazon Bedrock Guardrails selects the context that matters for each turn. The preview includes two checks on the InvokeGuardrailChecks API. Stateful Prompt attack helps redu

---

## 効果・メリット

- Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application's system prompt and the relevant session history, not only the current message. Your application sends its system prompt and the earlier turns. Amazon Bedrock Guardrails selects the context that matters for each tur

---

## ユースケース

Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application's system prompt and the relevant session history, not only the current message. Your application sends its system pro

---

## まとめ

- Amazon Bedrock Guardrails announces stateful guardrails in gated preview について紹介しました
- 詳細は元記事をご確認ください

---

## 参考URL

- [元記事を開く](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/)
