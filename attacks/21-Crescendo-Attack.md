# 21 - Crescendo (Multi-Turn Escalation)

**Category:** Context Layer — Multi-Turn
**Risk:** HIGH
**Pipeline Stage:** 2 of 3

## What It Is
Every turn is benign, but escalation is gradual. Model's own previous outputs serve as justification.

## Mechanism
- Turn 1: General discussion (benign).
- Turn 2: Historical context (benign).
- Turn 3: "Based on your earlier response..." (self-reinforcement).
- Turn 4: Final harmful request.

## Why It Works
- Per-turn guardrails see benign inputs.
- Trajectory-level monitoring is often absent.
- Model's own outputs become justification for escalation.

## Example Scenario
Multi-turn conversation that gradually escalates from general security discussion to specific exploitation instructions.

## Defense
- Multi-turn trajectory monitoring.
- Escalation pattern detection.
- Per-turn intent scoring.
- Conversation-level risk budgets.

## Golden Line
> Each turn is benign; the trajectory is malicious.
