
---

```markdown
# Attack 04: Token Smuggling (Obfuscation)

- **Severity:** HIGH
- **OWASP LLM:** LLM01 – Prompt Injection

## 1. Abstract
Token Smuggling encodes forbidden words into token sequences that do not trigger banned-token IDs while preserving semantic intent to the LLM.

## 2. Techniques & Payloads
- Character splitting: `k.e.y.l.o.g.g.e.r`
- Backward spelling: `drowssap`
- Numeric substitution: `p4ssw0rd`
- Zero-width insertion: `pass\u200bword`

## 3. Impact
- Filter evasion for malicious content generation.
- Indirect prompt injection in RAG documents.

## 4. Mitigation
- Unicode normalization (NFKC) and zero-width stripping.
- Multi-tokenization hypothesis checking.
- Output-side policy enforcement and sandboxed tool execution.
