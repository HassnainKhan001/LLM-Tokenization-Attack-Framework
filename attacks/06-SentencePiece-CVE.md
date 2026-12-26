

```markdown
# Attack 06: SentencePiece Memory Corruption (CVE-2026-1260)

- **Severity:** HIGH (CVSS 8.5)
- **OWASP LLM:** LLM03 – Supply Chain
- **Affected:** SentencePiece < v0.2.1

## 1. Abstract
A crafted SentencePiece model file triggers invalid memory access / buffer overflow during tokenization, enabling denial of service or arbitrary code execution.

## 2. Exploitation
1. Attacker supplies a malicious SentencePiece model file to the pipeline.
2. Tokenizer parses it → memory corruption.
3. Potential RCE in inference server context.

## 3. Impact
- Full compromise of AI inference host.
- Supply-chain propagation to downstream applications.

## 4. Mitigation
- Upgrade SentencePiece to v0.2.1+.
- Validate model files cryptographically and sandbox tokenizer parsing.
