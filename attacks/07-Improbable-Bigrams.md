# Attack 07: Improbable Bigrams (Incomplete Tokens)

- **Severity:** MEDIUM
- **OWASP LLM:** LLM09 – Misinformation

## 1. Abstract
Byte-level BPE can emit incomplete tokens (stray bytes) dependent on neighboring tokens. Out-of-distribution bigram combinations force hallucinatory behavior.

## 2. Exploitation
Construct inputs with improbable adjacent byte/token pairs; compare alternative tokenizations where hallucination drops drastically (~90%).

## 3. Impact
- Hallucination injection, unreliable outputs, blind-spot manipulation.

## 4. Mitigation
- Strict tokenizer configuration; avoid raw byte-level fallback.
- Input normalization and distribution anomaly detection.
