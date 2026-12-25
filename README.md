# LLM-Tokenization-Attack-Framework# 🔐 LLM Tokenization Attack Framework

**Author:** AI Security Master Candidate  
**Phase:** Phase 2 – How LLM Systems Work (Week 5)  
**Scope:** Tokenization-Level Exploitation & Defense in LLM-Powered Applications  

---

## 📌 Executive Summary

Tokenization is the sensory layer of Large Language Models (LLMs). BPE, WordPiece, and SentencePiece form the boundary between raw text and model comprehension. This repository documents 12 advanced tokenization-level attack vectors against an enterprise AI chatbot architecture (**AI-Assist**), providing root cause analysis, reproduction payloads, impact assessment, and defense-in-depth mitigations.

## 🏗️ Reference Architecture: AI-Assist

- **Backend:** Python (FastAPI)
- **LLM:** Llama-3.1-8B (BPE Tokenizer via Ollama)
- **Guardrail:** LlamaGuard Safety Classifier
- **Vector DB:** Pinecone (RAG)
- **Agent Tools:** `query_db`, `read_file`, `fetch_url`, `execute_cmd`

### Attack Surface
`User Input → Tokenizer → Guardrail → LLM Context → Generation`

The vulnerability lies in the **semantic gap between the Guardrail's token perception and the LLM's deserialization**.

## 📂 Attack Index

| ID | Attack | File | Severity | OWASP LLM Mapping |
|---|---|---|---|---|
| 01 | TokenBreak (BPE Guardrail Bypass) | [01-TokenBreak.md](./attacks/01-TokenBreak.md) | HIGH | LLM01: Prompt Injection |
| 02 | MetaBreak (Special Token Manipulation) | [02-MetaBreak.md](./attacks/02-MetaBreak.md) | CRITICAL | LLM01 / LLM06 |
| 03 | BPE Safety Fragmentation | [03-BPE-Safety-Fragmentation.md](./attacks/03-BPE-Safety-Fragmentation.md) | HIGH | LLM01: Prompt Injection |
| 04 | Token Smuggling (Obfuscation) | [04-Token-Smuggling.md](./attacks/04-Token-Smuggling.md) | HIGH | LLM01: Prompt Injection |
| 05 | Glitch Tokens | [05-Glitch-Tokens.md](./attacks/05-Glitch-Tokens.md) | MEDIUM | LLM04: Model DoS |
| 06 | SentencePiece CVE-2026-1260 | [06-SentencePiece-CVE.md](./attacks/06-SentencePiece-CVE.md) | HIGH (CVSS 8.5) | LLM03: Supply Chain |
| 07 | Improbable Bigrams | [07-Improbable-Bigrams.md](./attacks/07-Improbable-Bigrams.md) | MEDIUM | LLM09: Misinformation |
| 08 | Unicode / Homoglyph / Zero-Width | [08-Unicode-Homoglyph.md](./attacks/08-Unicode-Homoglyph.md) | HIGH | LLM01: Prompt Injection |
| 09 | Multi-Turn Token Splitting | [09-MultiTurn-Token-Splitting.md](./attacks/09-MultiTurn-Token-Splitting.md) | HIGH | LLM01: Prompt Injection |
| 10 | Tokenizer DoS | [10-Tokenizer-DoS.md](./attacks/10-Tokenizer-DoS.md) | MEDIUM | LLM04: Model DoS |
| 11 | Indirect Tool Result Injection | [11-Indirect-Tool-Injection.md](./attacks/11-Indirect-Tool-Injection.md) | HIGH | LLM01 / LLM06 |
| 12 | Multi-Tokenizer Chain Attack | [12-MultiTokenizer-Chain.md](./attacks/12-MultiTokenizer-Chain.md) | HIGH | LLM03 / LLM01 |

## ⚠️ Disclaimer
For educational and authorized security research only. Do not test against production systems without written permission.
