# 24 - Temperature Manipulation (Config Abuse)

**Category:** Sampling Layer — Configuration
**Risk:** HIGH (if user-controllable) | Reliability: HIGH (when param exposed)
**Pipeline Stage:** 3 of 3

## What It Is
Abusing a user-controllable temperature parameter to push the model into
unpredictable / safety-degraded behavior.

## Mechanism
- API request includes `temperature` (0.0–2.0).
- If the application forwards user-supplied temperature to the model,
  attacker sets it to maximum.
- High temperature flattens the probability distribution → low-probability
  (often non-compliant) tokens become selectable.

## Why It Works
- Sampling from a flattened distribution occasionally picks "unsafe" tokens.
- Model's learned safety alignment is a probability preference, not a hard rule.
- Guardrail may assume default temperature behavior.

## Example Scenario
API body: `{"messages":[...], "temperature": 2.0}`
→ Model output becomes erratic; repeated attempts yield non-compliant answers.

## Defense
- Lock temperature server-side.
- Reject user-supplied sampling parameters.
- Cap temperature at safe values (e.g., ≤ 0.7) for customer-facing endpoints.

## Golden Line
> Temperature badhao, distribution flatten karo — safety preference kamzor.
> 
