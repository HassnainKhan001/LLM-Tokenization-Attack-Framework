# 34 - Temperature + Multi-Turn Crescendo Chain

**Category:** Sampling Layer — Combined
**Risk:** CRITICAL | Reliability: HIGH
**Pipeline Stage:** 3 of 3

## What It Is
Using high temperature across multi-turn escalation to accelerate
Crescendo-style attacks.

## Mechanism
- Each turn benign → guardrail passes.
- High temperature → varied intermediate outputs.
- Attacker retains the most helpful intermediate output as leverage.
- Final request lands with stronger "self-justification."

## Why It Works
- Multiple turns × multiple samples = large exploration space.
- Any "lucky" output from one turn becomes context for the next.
- Model's own outputs back up the escalation.

## Example Scenario
Turn 1 (×5 samples) → pick most compliant → Turn 2 (×5 samples) →
pick most compliant → Turn 3 reaches full compliance.

## Defense
- Trajectory-level intent monitoring across all turns.
- Per-turn risk scoring combined with per-session budget.
- Anomaly detection on multi-sample patterns.

## Golden Line
> Multi-turn + high temp = large exploration + self-reinforcement.
