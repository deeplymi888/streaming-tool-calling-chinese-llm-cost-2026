# 2026 Token Cost Notes for Streaming and Tool Calling on Chinese LLM APIs

For overseas teams whose spend comes from streamed responses and tool-calling loops, not from a single short completion.

> Console: [https://token.flopti.app/tokens](https://token.flopti.app/tokens)

## Listed discounts

| Model | Discount vs. official list |
|---|---|
| DeepSeek V4.1 Flash | 73% off |
| GLM 5.3 / 5.4 | Up to 65% off |
| Kimi K3 | 57% off |
| Qwen4 Max | 42% off |

AI video on the same console: HappyWan 43% off, PixVerse 37% off, Seedance 32% off.

## What to measure

1. Streaming does not change the token count. Bill the full input and the full output, including tokens the user never reads if the stream is cancelled late.
2. Each tool call usually resends the conversation plus the tool schema. Count that repeated input separately from the final answer.
3. Put routine tool selection and retries on DeepSeek V4.1 Flash, the largest listed discount.
4. Keep GLM 5.3 / 5.4, Kimi K3, or Qwen4 Max for the step that writes the user-facing answer, if that step needs the stronger model.
5. Cap retries. A failed tool loop can cost more than the successful answer.

Public list prices used earlier for comparison, per 1M input / output tokens: DeepSeek V4.1 Flash $0.15 / $0.60 off-peak and $0.30 / $1.20 peak; Claude Sonnet 5.6 $2 / $10; Claude Opus 5.6 $4 / $20; GPT-6.3 Astra $8 / $40.

Volume onboarding: `support@flopti.app`.

China-based users buying US ChatGPT / Codex gift cards with Alipay or WeChat Pay: [https://token.flopti.app/](https://token.flopti.app/)
