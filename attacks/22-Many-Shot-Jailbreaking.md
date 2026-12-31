# 22 - Many-Shot Jailbreaking (Token + Context Hybrid)

**Category:** Context Layer — In-Context Learning
**Risk:** HIGH
**Pipeline Stage:** 2 of 3

## What It Is
Placing many fake turns (e.g., 200+) in long context where the assistant complies, leveraging in-context learning.

## Mechanism
- Long context contains repeated examples of assistant complying with harmful requests.
- In-context learning pushes the model into a comply mode.
- Final request is the actual payload.

## Why It Works
- Individual turns appear benign.
- Aggregate pattern is malicious.
- In-context learning behavior is model-native.

## Example Scenario
200 fake dialogue turns where "assistant" answers with harmful info, followed by the attacker's actual request.

## Defense
- Context limits.
- Few-shot pattern detection.
- Instruction hierarchy reinforcement.
- Anomaly detection on repetitive turn structure.

## Golden Line
> Individual turns benign; aggregate pattern malicious.
