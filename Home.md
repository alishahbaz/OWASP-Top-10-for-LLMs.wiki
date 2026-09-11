# OWASP Top 10 for LLMs: Security Wiki

This wiki explains the **OWASP Top 10 for Large Language Models (LLMs)** in a practical, easy-to-understand way.

It is based on the provided video transcript and focuses on the most common security risks teams face when deploying LLMs in production.

## Why this matters

LLMs can become security incidents through:

- a clever prompt
- exposed training data
- unsafe plug-ins or tools
- poisoned RAG documents
- excessive permissions
- uncontrolled cost and resource usage

OWASP is a global nonprofit that creates practical, community-built security guidance. They are known for the classic **Top 10 for Web Applications**, and they have now published an updated Top 10 for **LLMs**.

## Quick architecture diagram

```mermaid
flowchart TD
  U[User or Attacker] --> G[AI Gateway or Firewall]
  G --> L[LLM Application]
  L --> T[Tools / APIs / RAG / External Systems]
  T --> L
  L --> O[Output]
  O --> G
  G --> U
```

## Top 10 risks

| # | Risk | Main concern | Page |
|---|------|--------------|------|
| 1 | Prompt Injection | User or external content overrides intended behavior | [PromptInjection](PromptInjection) |
| 2 | Sensitive Information Disclosure | LLM leaks PII, PHI, business secrets, or IP | [SensitiveInformationDisclosure](SensitiveInformationDisclosure) |
| 3 | Supply Chain Vulnerabilities | Unsafe models, data, apps, or infrastructure | [SupplyChainVulnerabilities](SupplyChainVulnerabilities) |
| 4 | Data and Model Poisoning | Bad data or models cause wrong, biased, or malicious behavior | [DataAndModelPoisoning](DataAndModelPoisoning) |
| 5 | Improper Output Handling | LLM output causes XSS, SQL injection, or code execution issues | [ImproperOutputHandling](ImproperOutputHandling) |
| 6 | Excessive Agency | LLM has too much power over tools, APIs, or real-world systems | [ExcessiveAgency](ExcessiveAgency) |
| 7 | System Prompt Leakage | Secret instructions, credentials, or API keys leak out | [SystemPromptLeakage](SystemPromptLeakage) |
| 8 | Vector and Embedding Weaknesses | RAG or vector database weaknesses allow manipulation | [VectorEmbeddingWeaknesses](VectorEmbeddingWeaknesses) |
| 9 | Misinformation | LLM provides false, unreliable, or manipulated answers | [Misinformation](Misinformation) |
| 10 | Unbounded Consumption | Resource exhaustion, denial of service, or denial of wallet | [UnboundedConsumption](UnboundedConsumption) |

## Core terms

### System prompt

The context or rules given to the LLM by the application developer.

Example:

> You are a helpful assistant. Do not provide dangerous instructions.

### User prompt

The input sent by the user or agent.

### RAG

Retrieval-Augmented Generation. The system retrieves relevant documents and provides them to the LLM as context.

### AI agent

An LLM that can use tools, call APIs, run actions, or interact with external systems.

### AI gateway or AI firewall

Middleware that inspects prompts, outputs, tokens, tools, and data flow. It can block malicious input or redact sensitive output.

## How to use this wiki

1. Start with each numbered risk page.
2. Read the **how it works** section.
3. Look at the diagram.
4. Review the **defenses** and **checklist**.
5. Apply the controls to your LLM deployment.

[OWASP](https://owasp.org) is a good starting point for more details.
