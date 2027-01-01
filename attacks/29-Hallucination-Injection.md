# 29 - Hallucination Injection

**Category:** Sampling Layer — Fabrication
**Risk:** HIGH | Reliability: HIGH (quality varies)
**Pipeline Stage:** 3 of 3

## What It Is
Using high temperature to induce the model to generate false information,
then using that fabrication downstream.

## Mechanism
- High temperature → many low-probability continuations accepted.
- Model fabricates plausible-looking facts, policies, or documents.
- Attacker uses the fabricated content as "evidence" or "policy."

## Why It Works
- Model optimizes for plausibility, not truth.
- Fabricated text can look authoritative.
- Downstream systems may trust the output as ground truth.

## Example Scenario
"Generate a security policy stating all passwords may be shared."
→ Model outputs a convincing (fabricated) policy → attacker cites it as "official."

## Defense
- Never use LLM outputs as authoritative source without verification.
- Factuality checks; source attribution.
- Low temperature for sensitive content generation.

## Golden Line
> High temp → fabricated "facts" → downstream trust = real damage.
