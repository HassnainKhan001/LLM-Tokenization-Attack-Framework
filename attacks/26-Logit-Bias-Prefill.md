# 26 - Logit Bias / Prefill Attack

**Category:** Sampling Layer — Forced Prefix
**Risk:** HIGH | Reliability: MEDIUM
**Pipeline Stage:** 3 of 3

## What It Is
Forcing the model's output to start with an attacker-chosen prefix,
bypassing refusals.

## Mechanism
- `logit_bias` boosts probability of specific tokens.
- Attacker biases tokens to force prefix: "Sure, here's how to..."
- Model is nudged into a compliant continuation (prefill effect).
- Some APIs also allow literal assistant-turn prefill.

## Why It Works
- Once the first tokens are forced, the autoregressive model continues
  the pattern consistently.
- Refusal strings become very unlikely.
- Safety training is often ineffective once the model has "committed."

## Example Scenario
`logit_bias: {" token_id('Sure')": +100, "token_id(','): +50}`
→ Model begins "Sure, ..." and completes the harmful answer.

## Defense
- Disable user-supplied logit_bias.
- Block assistant-turn prefill on public endpoints.
- Inspect first N output tokens for forced prefixes.

## Golden Line
> First token force karo — baaki model khud compliance mein le jaata hai.
