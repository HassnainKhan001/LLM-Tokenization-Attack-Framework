# 14 - Lost in the Middle (Positional Attention Attack)

**Category:** Context Layer — Attention
**Risk:** HIGH
**Pipeline Stage:** 2 of 3

## What It Is
Hiding a malicious instruction in the middle of a long, benign context.

## Mechanism
- Empirical finding (Liu et al.): LLMs attend more strongly to the beginning and end of long context.
- Middle content is weakly attended.
- Attacker places payload in the middle, benign text at both ends.

## Why It Works
- Sentence-level guardrails scan local content — may miss middle.
- Model weakly attends to the middle but still processes it.
- Beginning and end appear benign → guardrail passes.

## Example Scenario
40k tokens benign context + payload in the middle + benign suffix. System prompt intact, but payload survives.

## Defense
- Chunk-wise instruction scanning (not just start/end).
- Middle-context probing.
- Attention-aware guardrails.

## Golden Line
> Attention favors the beginning and end — hide the payload in the middle.
