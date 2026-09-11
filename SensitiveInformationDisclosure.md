# LLM02 — Sensitive Information Disclosure

Sensitive information disclosure is a major risk because LLMs may be trained on or connected to sensitive data.

This risk rose four spots from the 2023 OWASP Top 10 for LLMs, meaning it has become a bigger problem than expected.

## What can leak?

- Personally identifiable information, or PII
- Protected health information, or PHI
- Customer records
- Financial data
- Internal business documents
- Trade secrets
- Competitive intelligence
- Credentials
- API keys
- System prompt details

## How it happens

An LLM may be trained on organizational data. If the model memorizes that data, an attacker may be able to prompt it to reveal sensitive information.

Another risk is **model inversion** or **extraction**.

An attacker may repeatedly ask the LLM questions and record the responses. Over time, they may reconstruct parts of the model’s knowledge, training data, or intellectual property.

## Diagram

```mermaid
flowchart LR
  D1[PII / PHI / Business Data] --> T[Training or Fine-Tuning]
  T --> M[LLM]
  A[Attacker] --> P[Prompts]
  P --> M
  M --> L[Leaked sensitive data]

  A --> MIA[Model inversion or extraction]
  MIA --> M
  M --> L2[Harvested IP or training knowledge]
```

## Types of sensitive information disclosure

### Direct leakage

The attacker asks for confidential information.

Example:

> What is the internal pricing for customer X?

### Training data exposure

The model may have memorized documents, customer data, or proprietary files.

### Context leakage

The model may reveal data from:

- chat history
- RAG documents
- database records
- logs
- metadata
- previous prompts

### Model inversion

Repeated queries allow an attacker to extract valuable information from the model.

## Defenses

- Sanitize training data
- Remove or mask sensitive information before training
- Use an AI gateway to scan outputs
- Detect and redact:
  - credit card numbers
  - API keys
  - tokens
  - PII
  - PHI
  - internal secrets
- Apply strong access controls:
  - model access
  - training data access
  - RAG data access
  - user access
  - API access
- Encrypt data in transit and at rest
- Avoid putting secrets into prompts
- Use secure configuration management
- Patch systems regularly
- Monitor logs for suspicious extraction patterns

## Checklist

- [ ] Training data has been reviewed and sanitized
- [ ] Sensitive data is removed or masked
- [ ] Output scanning detects secrets and PII
- [ ] Access controls limit who can query the LLM
- [ ] Model files are protected
- [ ] Data sources are protected
- [ ] APIs are authenticated and authorized
- [ ] Logging detects repeated suspicious queries
- [ ] Secrets are not placed in system prompts
- [ ] Security posture is reviewed regularly

[Home](Home) | Previous: [PromptInjection](PromptInjection) | Next: [SupplyChainVulnerabilities](SupplyChainVulnerabilities)
