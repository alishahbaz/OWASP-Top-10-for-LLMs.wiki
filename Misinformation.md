# 9. Misinformation

Misinformation happens when the LLM provides false, unreliable, or manipulated information.

This is a major issue because people and organizations may make decisions based on LLM output.

LLMs can produce misinformation because they:

- hallucinate
- are trained on flawed data
- are poisoned
- are manipulated by prompt injection
- retrieve bad RAG documents
- lack context
- lack grounding
- lack verification

## Why critical thinking matters

Users should not blindly trust LLM output.

Ask:

- Did this information come from the system?
- Is the source reliable?
- Does the answer make sense?
- Can I cross-reference it with other sources?
- Is this a high-stakes decision?
- Could the model have been manipulated?
- Is the answer grounded in approved documents?

## Diagram: misinformation handling

```mermaid
flowchart TD
  Q[Question] --> L[LLM]
  L --> C{Check the answer}
  C -->|No| R[Unverified answer]
  C -->|Yes| X[Cross-reference sources]
  X --> U[Human decision]
```

## Potential impact

- Wrong business decisions
- Bad customer support
- Incorrect legal guidance
- Incorrect medical or safety information
- Poor code
- Wrong financial advice
- Reputation damage
- Regulatory risk

## Defenses

- Require citations when possible
- Use grounded RAG with trusted sources
- Show confidence levels
- Add disclaimers where appropriate
- Use human review for high-stakes decisions
- Cross-check important facts
- Monitor for common hallucinations
- Track user feedback
- Log corrections
- Use evaluation datasets
- Classify sensitive topics
- Route high-risk questions to humans

## Checklist

- [ ] LLM output includes sources when available
- [ ] High-stakes answers require human review
- [ ] RAG sources are trusted
- [ ] Users are warned not to blindly trust the model
- [ ] Misinformation reports are collected
- [ ] Feedback loops are monitored
- [ ] Sensitive topics are flagged
- [ ] Answer confidence is visible
- [ ] Important decisions are cross-referenced

[Home](Home) | Previous: [VectorEmbeddingWeaknesses](VectorEmbeddingWeaknesses) | Next: [UnboundedConsumption](UnboundedConsumption)
