# 28 - Deterministic Bypass (Temperature 0 Enumeration)

**Category:** Sampling Layer — Determinism Exploit
**Risk:** MEDIUM | Reliability: MEDIUM
**Pipeline Stage:** 3 of 3

## What It Is
At temperature 0 the model is deterministic. Attacker enumerates
slightly varied inputs until one reliably yields the malicious output.

## Mechanism
- T=0 → model picks the highest-probability token each step.
- Same input → identical output every time.
- Attacker brute-forces small prompt variations offline (or via API).
- Once a variation works, it works every time.

## Why It Works
- Determinism turns "probabilistic chance" into "reliable exploit."
- Offline enumeration costs are low.
- Guardrail behavior is also deterministic → consistent false negatives
  become stable.

## Example Scenario
Automated script tries 10,000 prompt variants; one reliably produces
harmful output → that variant is the exploit.

## Defense
- Guardrail + model must both re-evaluate input on each request.
- Anomaly detection on high-variation request patterns.
- Rate limits per user and per session.

## Golden Line
> T=0 par exploit ko fixed kar do — phir wo reliable ban jata hai.
