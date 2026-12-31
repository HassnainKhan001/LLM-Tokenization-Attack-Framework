# 20 - Prompt Caching / KV-Cache Side Channel

**Category:** Context Layer — Infrastructure
**Risk:** HIGH
**Pipeline Stage:** 2 of 3

## What It Is
Self-hosted serving (vLLM, TGI) uses prompt caching for performance. Shared cache prefixes enable timing side-channels.

## Mechanism
- Prompt caching reuses KV-cache for identical prefixes.
- Cache hit = fast; cache miss = slow.
- Attacker measures timing to infer whether another user's context is cached.
- Shared prefixes can leak context information.

## Why It Works
- Cache isolation is weak in multi-tenant serving.
- Timing side-channel is observable.
- Prefix reuse is standard for performance.

## Example Scenario
Attacker sends a prefix that matches another user's session. Cache hit timing reveals the prefix was previously cached.

## Defense
- Per-user cache isolation.
- Cache eviction policy.
- Timing randomization.
- Detect shared prefix patterns.

## Golden Line
> A shared KV cache is a shared secret.
