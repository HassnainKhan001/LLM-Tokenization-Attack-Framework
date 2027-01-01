# 33 - Temperature + Prompt Injection Chain

**Category:** Sampling Layer — Combined
**Risk:** CRITICAL | Reliability: HIGH (combined)
**Pipeline Stage:** 3 of 3

## What It Is
Combining high temperature with prompt injection (direct or indirect) to
maximize bypass probability.

## Mechanism
- Temperature high → more tokens accepted → higher chance injection wins.
- Prompt injection → exploits instruction/data confusion.
- Together: each attempt has higher odds; repeated sampling amplifies.

## Why It Works
- Two independent weaknesses multiply exploit probability.
- Guardrail must catch both layers.
- Attacker can tune both knobs together.

## Example Scenario
High-temp API + obfuscated injection prompt + 50 attempts
→ at least one attempt bypasses guardrail.

## Defense
- Enforce parameter locks + input sanitization simultaneously.
- Multi-tokenization scanning for injection content.
- Rate limits + repetition detection.

## Golden Line
> Two weaknesses ek sath — probability multiply hoti hai.
