# 6. Excessive Agency

Excessive agency happens when an LLM or AI agent is given too much power.

An LLM with tools can:

- call APIs
- send emails
- create tickets
- run code
- access databases
- control smart systems
- make financial decisions
- update records
- execute real-world actions

If that system is manipulated by prompt injection or makes a hallucinated decision, the impact can be much larger.

## Why this matters

A regular chatbot risk may only produce a bad answer.

An agentic LLM risk can produce a bad action.

If the model has access to sensitive systems, a prompt injection or hallucination can lead to real-world harm.

## Diagram: excessive agency

```mermaid
flowchart TD
  I[Injected prompt or hallucination] --> A[Agentic LLM]
  A --> T1[Tools]
  A --> T2[APIs]
  A --> T3[Plugins]
  A --> T4[External Systems]
  T1 --> R[Real-world impact]
  T2 --> R
  T3 --> R
  T4 --> R
```

## Examples

- The LLM sends an email to the wrong recipient
- The LLM deletes a database table
- The LLM makes an unauthorized purchase
- The LLM changes a production setting
- The LLM exposes internal credentials
- The LLM triggers a physical or IoT system
- The LLM calls a privileged API without approval

## Hallucinations increase the risk

Even without an attacker, an LLM may imagine an action that should not happen.

If the LLM has high permissions, a hallucination can become an operational or safety incident.

## Defenses

- Least privilege
- Scoped credentials
- Human approval for sensitive actions
- Sandbox execution
- Action allow-lists
- Rate limits
- Audit logging
- Kill switch
- Separate environments
- Prevent direct access to production systems
- Use AI gateway controls
- Require confirmation for irreversible actions

## Checklist

- [ ] The LLM has only the permissions it needs
- [ ] API credentials are scoped
- [ ] Sensitive actions require approval
- [ ] Production access is restricted
- [ ] Tool calls are logged
- [ ] Action allow-lists are defined
- [ ] Rate limits are enabled
- [ ] A kill switch exists
- [ ] Agents cannot make irreversible actions without confirmation
- [ ] Human review is required for high-risk operations

[Home](Home) | Previous: [ImproperOutputHandling](ImproperOutputHandling) | Next: [SystemPromptLeakage](SystemPromptLeakage)
