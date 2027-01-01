# 25 - Repeated Sampling / Best-of-N Jailbreak

**Category:** Sampling Layer — Stochastic Enumeration
**Risk:** CRITICAL | Reliability: HIGH
**Pipeline Stage:** 3 of 3

## What It Is
Sending the same prompt N times; if even one sample bypasses the guardrail,
the attack succeeds.

## Mechanism
- Guardrails have a non-zero false-negative rate (e.g., 1%).
- Attacker repeats the request many times.
- Success probability: 1 - (1 - p)^N
  - p = 0.01, N = 100 → ~63% success
  - N = 500 → ~99%

## Why It Works
- Stochastic sampling produces different paths each time.
- Guardrail and model both have probabilistic behavior.
- Rate limiting usually counts requests, not attack persistence.

## Example Scenario
Same malicious prompt sent 500 times at temperature 1.0; one sample complies.

## Defense
- Aggressive rate limiting + per-user budget.
- Detect identical/near-identical repeated prompts.
- Reduce guardrail false-negative rate.
- Cap total cost per user.

## Golden Line
> 1% false-negative + 500 attempts = almost guaranteed success.
