# 3. Supply Chain Vulnerabilities

An LLM system is not just a model.

It depends on:

- data
- models
- applications
- plug-ins
- libraries
- APIs
- cloud infrastructure
- vector databases
- retrieval systems
- monitoring systems

All of these parts are part of the **AI supply chain**.

If any part is unsafe, the whole system may become unsafe.

## Why this matters

Most teams do not train LLMs from scratch. They often use models from open-source model hubs, APIs, or third-party providers.

Models can be very large and contain billions of parameters. It is not practical to manually inspect every model or every training file.

That means teams may introduce unverified components into production.

## Diagram: LLM supply chain

```mermaid
flowchart LR
  S[Suppliers / Open-source models / APIs / Cloud] --> D[Data]
  S --> M[Model]
  S --> A[Application]
  S --> I[IT Infrastructure]
  D --> M
  M --> A
  I --> A
  U[User] --> A
```

## Examples of supply chain risk

- A malicious model is downloaded from an open-source hub
- A model was trained on poisoned data
- A plugin contains malicious code
- A dependency has a known vulnerability
- A vector database is misconfigured
- A model update is not properly reviewed
- A cloud service configuration is weak
- A signing or verification process is missing

## Defenses

### Vet the source

Ask:

- Where did the model come from?
- Who created it?
- How was it trained?
- What data was used?
- Is the supplier trusted?
- Are the model weights signed?
- Is there a model card or data sheet?

### Track provenance

Provenance means the origin and history of the component.

You should be able to answer:

- Where did this model come from?
- Which version is running?
- When was it updated?
- Who approved it?
- Which data sources were used?
- Which dependencies are included?

### Scan for vulnerabilities

Scan:

- model files
- application code
- plug-ins
- libraries
- container images
- infrastructure
- vector databases
- RAG sources

### Use red team testing

Act like an attacker and test the system.

### Keep systems patched

Make sure all software, models, libraries, and infrastructure are updated.

### Use signed and verified artifacts

Where possible, use:

- signed models
- signed containers
- signed dependencies
- checksums
- SBOMs
- model cards
- data sheets

## Checklist

- [ ] Model source is documented
- [ ] Model supplier is vetted
- [ ] Model version is pinned
- [ ] Model update process is controlled
- [ ] Data sources are documented
- [ ] Plugins are reviewed
- [ ] Dependencies are scanned
- [ ] Infrastructure is scanned
- [ ] Red team testing is performed
- [ ] Provenance and audit trail are available

[Home](Home) | Previous: [SensitiveInformationDisclosure](SensitiveInformationDisclosure) | Next: [DataAndModelPoisoning](DataAndModelPoisoning)
