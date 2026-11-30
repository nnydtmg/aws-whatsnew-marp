# Amazon Bedrock Guardrailsがステートフルガードレールのゲートプレビューを発表

Amazon Bedrock Guardrails announces stateful guardrails in gated preview

**カテゴリ:** What's New
**公開日:** 2026-11-29T17:00:00
**元記事:** [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/)

このページでは、AWS What's Newで発表された「Amazon Bedrock Guardrails announces stateful guardrails in gated preview」の内容を日本語で要約し、スライド形式で確認できます。

---

## 要約

Amazon Bedrock Guardrailsは、セッション履歴を考慮して評価するステートフルガードレールのゲートプレビューを開始いたしました。本機能は、マルチターンのチャットアシスタントやAIエージェントを運用し、プロンプト攻撃とセキュリティ脅威を検知したいお客様に適しております。

## このアップデートで何が変わったか

Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application's system prompt and the relevant session history, not only the current message. Your application sends its system prompt and the earlier turns. Amazon Bedrock Guardrails selects the context that matters for each turn. The preview includes two checks on the InvokeGuardrailChecks API. Stateful Prompt attack helps redu

## 対象ユーザー

Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application's system prompt and the relevant session history, not only the current message. Your application sends its system pro

## 活用シーン

Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application's system prompt and the relevant session history, not only the current message. Your application sends its system pro

## 詳細

Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application's system prompt and the relevant session history, not only the current message. Your application sends its system prompt and the earlier turns. Amazon Bedrock Guardrails selects the context that matters for each turn. The preview includes two checks on the InvokeGuardrailChecks API. Stateful Prompt attack helps reduce false positives on normal instructions that resemble attacks, such as a coding agent that is told to ignore generated files. It also helps detect attacks spread across turns or hidden in tool results. The security threat check reviews user prompts and agent tool calls. It flags connections to domains and IP addresses that AWS threat intelligence marks as malicious, commands that expose credentials or escalate privileges, and tool calls that break a security principle given the session so far. When your application calls the security threat check before a tool runs, it can stop the call, ask the user to confirm it or log it. The gated preview is available to allowlisted customers in US East (N. Virginia) and US West (Oregon) Regions. To request access, contact your AWS account team or request access at https://pages.awscloud.com/Amazon-stated-guardrails-preview.html. 新機能はAmazon Bedrock Guardrailsのステートフルガードレールのゲートプレビュー。システムプロンプトと関連するセッション履歴を用いて各リクエストを評価。InvokeGuardrailChecks APIにステートフルプロンプト攻撃チェックとセキュリティ脅威チェックが追加。誤検知の低減と複数ターンにまたがる攻撃の検出を支援。悪意のある接続や権限昇格、セキュリティ原則に反するツール呼び出しをフラグ。ツール実行前に呼び出しの停止、確認、または記録が可能。許可リストに登録されたお客様が米国東部（バージニア北部）および米国西部（オレゴン）リージョンで利用可能。

## 参考リンク

- [元記事](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/)