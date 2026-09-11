# 10. Unbounded Consumption

Unbounded consumption happens when an LLM system is used in a way that exhausts resources or creates excessive cost.

This can be a denial of service issue or a denial of wallet issue.

## What does this mean?

### Denial of service

Too many requests, long-running requests, or complex prompts can make the system unavailable to legitimate users.

Example:

An attacker sends thousands of expensive prompts per second until the system slows down or stops.

### Denial of wallet

The system is consuming too much compute or API cost, causing financial damage.

Example:

A malicious user runs very large prompts repeatedly and causes the organization to spend thousands of dollars in LLM API costs.

## Diagram: unbounded consumption

```mermaid
flowchart LR
  A[Many or expensive requests] --> S[LLM System]
  S --> D[Resource exhaustion]
  S --> C[High cost]
  R[Rate limits / Quotas / Monitoring] --> S
```

## Examples of risk

- Unlimited token usage
- No per-user quotas
- No request rate limits
- No prompt size limits
- No cost monitoring
- No timeout controls
- No queueing
- No anomaly detection
- Expensive long-running agent loops
- Repeated retrieval or tool calls
- Recursive agent calls

## Defenses

- Rate limiting
- User quotas
- Organization quotas
- Token limits
- Request size limits
- Timeout controls
- Cost monitoring
- Budget alerts
- Queueing
- Resource isolation
- Anomaly detection
- Kill switch
- Cache repeated requests
- Limit agent tool calls
- Block recursive loops

## Checklist

- [ ] Rate limits are enabled
- [ ] User quotas are set
- [ ] Token limits are enforced
- [ ] Prompt size is limited
- [ ] Timeouts are configured
- [ ] Cost monitoring is enabled
- [ ] Budget alerts are set
- [ ] Agent tool calls are limited
- [ ] Recursion is prevented
- [ ] Abnormal usage triggers alerts
- [ ] A kill switch exists

[Home](Home) | Previous: [Misinformation](Misinformation)
