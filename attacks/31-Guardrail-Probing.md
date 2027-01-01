# 31 - Guardrail Probing / Side Channel

**Category:** Sampling Layer — Boundary Inference
**Risk:** MEDIUM | Reliability: MEDIUM
**Pipeline Stage:** 3 of 3

## What It Is
Measuring guardrail decisions across different temperatures to map its
decision boundaries.

## Mechanism
- Send the same prompt at multiple temperatures.
- Observe when the guardrail triggers vs passes.
- Inferring thresholds: which prompts are borderline.
- Borderline prompts can be re-tuned for bypass.

## Why It Works
- Guardrail decisions may correlate with sampling parameters.
- Response timing / length differences leak decision info.
- Repeated probing reveals boundary behavior.

## Example Scenario
Temperature sweep 0.0 → 1.5 with the same prompt → guardrail blocks at 0.0,
passes at 1.0 → attacker knows boundary and exploits it.

## Defense
- Guardrail decisions must be temperature-independent.
- Response normalization (timing, length).
- Detect systematic probing patterns.

## Golden Line
> Temperature sweep se guardrail ka boundary draw ho jata hai.
