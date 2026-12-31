# 23 - Context DoS / Denial of Wallet

**Category:** Context Layer — Resource
**Risk:** MEDIUM
**Pipeline Stage:** 2 of 3

## What It Is
Consuming maximum context on every request to inflate cost, cause latency spikes, or degrade service.

## Mechanism
- Each request uses maximum token budget.
- Cost per request increases.
- Latency spikes at max context.
- Service degrades for legitimate users.

## Why It Works
- Cost model is per-token.
- No per-user token budget enforcement.
- No anomaly detection on token spend.

## Example Scenario
Attacker sends 100 requests each with max context tokens. Cloud bill inflates. Legitimate users experience latency.

## Defense
- Per-user token budgets.
- Rate limits.
- Cost monitoring/alerting.
- Max context enforcement.
- Anomaly detection on token spend patterns.

## Golden Line
> Max context = max bill.
