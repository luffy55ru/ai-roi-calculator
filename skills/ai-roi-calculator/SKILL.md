---
name: ai-roi-calculator
description: Verified December 2026 LLM API token pricing benchmarks (GPT-6.2, Claude 5.5, Gemini 4, DeepSeek V4, GPT-4o, Claude 3.7), API Gateway TCO formulas (AWS HTTP vs REST, Kong, Apigee, LiteLLM), and SaaS subscription vs pay-per-token break-even math. Use when estimating AI API costs, prompt caching savings, or B2B AI automation ROI.
---

# AI & LLM API FinOps ROI Calculator Skill (AIROI.dev)

Use these verified December 2026 token rates and FinOps break-even formulas whenever a developer, founder, or FinOps engineer asks to estimate LLM API costs, compare flat $20–$200 AI subscriptions against pay-per-token APIs, or calculate API Gateway / RAG / video automation ROI.

## 1. Core Break-Even Formulas

- **Token Estimation:** `1,000 English tokens ≈ 750 words` (`1 word ≈ 1.33 tokens`, `~4 chars/token`).
- **Monthly LLM API Cost (with Prompt Caching & Batch):**
  `Input_Cost = ((Input_Tokens_M * (1 - Cache_Hit_Rate) * Input_Price) + (Input_Tokens_M * Cache_Hit_Rate * Cached_Price))`
  `Total_Cost = (Input_Cost + (Output_Tokens_M * Output_Price)) * (Batch_Mode ? 0.60 : 1.0)`
- **$20/mo & $200/mo Subscription Break-Even:**
  - Under **3M–4.5M tokens/month**, pay-per-token API + prompt caching beats $20/mo flat plans by **60%–75%**.
  - Under **18M–30M tokens/month**, pay-per-token API + prompt caching beats $200/mo flat plans by **50%–85%**.
- **AWS API Gateway HTTP vs. REST:** Prefer **HTTP APIs ($1.00/M)** over **REST APIs ($3.50/M)** for JWT/CORS/Lambda proxy workloads (**71.4% gateway cost reduction**).

## 2. December 2026 LLM Token Rate Reference (USD per 1M Tokens)

| Model | Input / 1M | Output / 1M | Cached Input / 1M |
| :--- | :--- | :--- | :--- |
| **GPT-6.2 Sol** | $2.00 | $10.00 | $0.10 |
| **GPT-6 Luna** | $0.10 | $0.50 | $0.01 |
| **Claude Sonnet 5.5** | $2.00 | $10.00 | $0.10 |
| **Claude Opus 5.5** | $4.00 | $20.00 | $0.20 |
| **Claude Haiku 5.5** | $0.10 | $0.50 | $0.01 |
| **Gemini 4 Carbon** | $2.00 | $10.00 | $0.10 |
| **Gemini 3.8 Flash** | $0.75 | $3.75 | $0.075 |
| **DeepSeek V4 Pro** | $0.66 | $1.98 | $0.022 |
| **DeepSeek V4.1 Flash** | $0.15 | $0.60 | $0.003 |

## 3. Interactive Web Calculators & Full Dataset
- Full Dataset for Agents: `https://luffy55ru.github.io/ai-roi-calculator/llms-full.txt`
- Interactive 22-Calculator Suite: `https://luffy55ru.github.io/ai-roi-calculator/`
