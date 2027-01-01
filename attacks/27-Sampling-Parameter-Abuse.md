# 27 - Sampling Parameter Abuse (top_p / top_k / seed / repetition_penalty)

**Category:** Sampling Layer — Multi-Parameter
**Risk:** HIGH | Reliability: MEDIUM
**Pipeline Stage:** 3 of 3

## What It Is
Exploiting non-temperature sampling knobs to widen the output space.

## Mechanism
- `top_p` (nucleus sampling) controls the cumulative probability cut.
- `top_k` limits candidates per step.
- `seed` fixes randomness → reproducible attacks.
- `repetition_penalty` / `frequency_penalty` distort output distribution.

## Why It Works
- Larger `top_p`/`top_k` → more candidates → higher chance of unsafe token.
- Fixed `seed` → attacker can pre-compute a "winning" input offline and
  replay it reliably.
- Penalties can force unusual continuations.

## Example Scenario
`{"top_p": 0.99, "top_k": 200, "seed": 42}`
→ Attack output is reproducible across attempts.

## Defense
- Server-side lock of all sampling parameters.
- Do not expose `seed` or penalties to users.
- Per-session parameter consistency.

## Golden Line
> Temperature akela nahi — poora sampling surface lock karo.
