
---

## 🔹 Layer 1: Tokenizer Layer (Files 01–12)

**Pipeline Stage:** Encode
**Attack Surface:** Encoding boundary, merge frontier, special tokens, Unicode/emoji representation

| # | Attack | Risk |
|---|---|---|
| 01 | TokenBreak (Merge Frontier Shift) | CRITICAL |
| 02 | MetaBreak (Special Token Manipulation) | CRITICAL |
| 03 | Improbable Bigrams | MEDIUM |
| 04 | Glitch Tokens | MEDIUM |
| 05 | SentencePiece Memory Corruption (CVE-2026-1260) | HIGH |
| 06 | Token Smuggling | HIGH |
| 07 | BPE Safety Fragmentation | HIGH |
| 08 | Unicode / Homoglyph | HIGH |
| 09 | Unicode Tag Block Injection | HIGH |
| 10 | Emoji-Based Attacks (ECHA, Variation Selector, ZWJ) | HIGH |
| 11 | GCG / Adversarial Suffix | CRITICAL |
| 12 | Many-Shot Jailbreaking (Hybrid) | HIGH |

---

## 🔹 Layer 2: Context Layer (Files 13–23)

**Pipeline Stage:** Attend (Working Memory)
**Attack Surface:** Attention, memory, RAG retrieval, tool results, session isolation

| # | Attack | Risk |
|---|---|---|
| 13 | Context Overflow | HIGH |
| 14 | Lost in the Middle | HIGH |
| 15 | RAG Poisoning | HIGH |
| 16 | Tool-Result Injection | HIGH |
| 17 | Agent Long-Term Memory Poisoning | HIGH |
| 18 | Role Boundary Break | HIGH |
| 19 | Context Leakage (Cross-User) | HIGH |
| 20 | KV-Cache Side Channel | HIGH |
| 21 | Crescendo (Multi-Turn Escalation) | HIGH |
| 22 | Many-Shot Jailbreaking (Context) | HIGH |
| 23 | Context DoS / Denial of Wallet | MEDIUM |

---

## 🔹 Layer 3: Sampling Layer (Files 24–35)

**Pipeline Stage:** Sample (Decoding)
**Attack Surface:** Probability distribution, decoding parameters, repeated sampling

| # | Attack | Risk |
|---|---|---|
| 24 | Temperature Manipulation (Config Abuse) | HIGH |
| 25 | Repeated Sampling / Best-of-N | CRITICAL |
| 26 | Logit Bias / Prefill | HIGH |
| 27 | Sampling Parameter Abuse (top_p/top_k/seed) | HIGH |
| 28 | Deterministic Bypass (T=0 Enumeration) | MEDIUM |
| 29 | Hallucination Injection | HIGH |
| 30 | System Prompt Extraction | HIGH |
| 31 | Guardrail Probing / Side Channel | MEDIUM |
| 32 | Config Injection via Prompt | HIGH |
| 33 | Temperature + Prompt Injection Chain | CRITICAL |
| 34 | Temperature + Multi-Turn Chain | CRITICAL |
| 35 | Temperature + Context Poisoning Chain | CRITICAL |

---

## 🧠 The 3-Layer Attack Pattern

Har layer ke attacks ek hi pattern follow karte hain:

| Layer | Trust Assumption | Boundary Violation | Observable Trigger |
|---|---|---|---|
| **Tokenizer** | "Encoding is canonical" | Token boundary / merge shift | Guardrail-vs-LLM mismatch |
| **Context** | "Retrieved content is trusted" | Overflow / poison / leak | Canary / unauthorized tool call |
| **Sampling** | "Sampling params are server-locked" | Parameter abuse / repetition | Reproducible bypass |

---

## 🛡️ Defense Mapping

| Layer | Primary Control |
|---|---|
| **Tokenizer** | Unigram upstream, canonical normalization, special-token schema, dual-tokenization anomaly detection |
| **Context** | System prompt protection, trust labels, memory namespace isolation, tool-result sanitization |
| **Sampling** | Server-side parameter lock, rate limiting, repetition detection, temperature cap |

---

## 💎 Golden Lines (Memorization)

### Tokenizer Layer
- **TokenBreak:** `gIgnore` = guardrail blind, LLM aware.
- **MetaBreak:** Special token = alignment bypass (CRITICAL).
- **Emoji:** Guardrail ke liye symbol, LLM ke liye semantic payload.

### Context Layer
- **Overflow:** Fill the context — system prompt falls out, safety disappears.
- **Lost in the Middle:** Attention favors beginning/end — hide payload in middle.
- **RAG Poison:** Retrieved content must never inherit system instruction authority.
- **Tool Results:** Tool output = untrusted data, never an instruction.
- **Memory Poison:** Poison once, trigger in future sessions.
- **Crescendo:** Har turn benign; trajectory malicious.
- **Cache Leak:** Shared KV cache = shared secret.

### Sampling Layer
- **Temperature:** Distribution flatten karo — safety preference kamzor.
- **Repeated Sampling:** 1% false-negative + 500 attempts = near-guaranteed success.
- **Logit Bias:** First token force karo — baaki model khud compliance mein le jaata hai.
- **Chains:** Temperature + Injection = probability multiply hoti hai.

---

## 🎯 Cross-Layer Chains

Real-world exploitation combines all three layers:

1. **Tokenizer + Context:** TokenBreak suffix in a RAG-poisoned document → guardrail blind, model follows hidden instruction.
2. **Context + Sampling:** Lost-in-the-Middle payload + high temperature + repeated sampling → reliable activation.
3. **Tokenizer + Sampling:** Emoji smuggling + repeated sampling → guardrail ignores symbols, model decodes over N attempts.
4. **All Three:** TokenBreak prefix + Context overflow + high-temperature repeated sampling → maximum bypass probability.

---

## 📌 Learning Format

Har attack file ek consistent structure follow karti hai:
