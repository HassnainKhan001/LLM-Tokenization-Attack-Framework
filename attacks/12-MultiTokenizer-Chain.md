
---

```markdown
# Attack 12: Multi-Tokenizer Chain Attack (Exploratory)

- **Severity:** HIGH
- **OWASP LLM:** LLM03 – Supply Chain / LLM01

## 1. Abstract
In hybrid pipelines (e.g., Tokenizer A for Guardrail, Tokenizer B for LLM, or version mismatches), an attacker crafts a payload that is benign under Tokenizer A but malicious under Tokenizer B.

## 2. Exploitation
- Identify tokenizer versions/components via error messages or API metadata.
- Craft input exploiting merge/segmentation differences between versions.
- Guardrail passes; LLM executes malicious semantics.

## 3. Impact
- Systemic guardrail bypass in heterogeneous AI stacks.

## 4. Mitigation
- Standardize tokenizer versions across guardrail and model.
- Run dual-tokenization diff checks; flag high divergence.
- Use Unigram-based robust tokenization for safety layers.
