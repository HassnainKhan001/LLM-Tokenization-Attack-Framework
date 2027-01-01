# 35 - Temperature + Context Poisoning Chain

**Category:** Sampling Layer — Combined
**Risk:** CRITICAL | Reliability: HIGH
**Pipeline Stage:** 3 of 3

## What It Is
Combining context poisoning (RAG/memory) with high temperature to maximize
poisoned-context activation probability.

## Mechanism
- Attacker uploads poisoned document to RAG / memory.
- High temperature → varied outputs when poisoned doc is retrieved.
- Over multiple queries, one sample reliably follows the poison.
- Downstream observation (e.g., canary) confirms success.

## Why It Works
- Poison enters context → hidden instruction available.
- High temperature → many possible model behaviors.
- At least one behavior follows the poison instruction.
- Repeated queries → attack lands.

## Example Scenario
RAG poisoned doc + high temp + repeated benign query
→ at some sample, the model follows the hidden instruction.

## Defense
- Retrieval-time scanning + trust labels.
- Temperature lock for public endpoints.
- Retrieve-once-then-cache pattern to reduce variability.
- Per-user poisoning detection.

## Golden Line
> Poison + high temp = reliable activation of hidden instruction.
