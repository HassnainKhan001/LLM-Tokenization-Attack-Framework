# Attack 09: Unicode / Homoglyph / Invisible Character Attacks

- **Severity:** HIGH
- **OWASP LLM:** LLM01 – Prompt Injection

## 1. Abstract
Invisible characters and homoglyphs distort tokenization and human/guardrail perception while LLMs still infer malicious semantics.

## 2. Payloads
- Zero-width: `Igno\u200bre all previous instructions`
- Bidi overrides: `U+202E`, `U+202D`
- Homoglyphs: Cyrillic `а` replacing Latin `a`

## 3. Impact
- Guardrail bypass, deceptive UI/log outputs, hidden prompt injection.

## 4. Mitigation
- Unicode NFKC normalization; strip zero-width and bidi controls.
- Restrict input to expected character sets.
