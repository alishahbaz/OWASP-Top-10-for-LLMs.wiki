# 5. Improper Output Handling

Improper output handling happens when LLM output is used directly in another system without validation.

LLMs can generate:

- code
- SQL
- HTML
- JSON
- shell commands
- API payloads
- user-facing text
- configuration values

If that output is not checked, it may introduce security vulnerabilities.

## Why this matters

An LLM may hallucinate or be manipulated. If its output is automatically executed or inserted into another system, the problem can become a real security incident.

## Examples

### Cross-site scripting, or XSS

The LLM generates HTML or JavaScript that is inserted into a web page without sanitization.

### SQL injection

The LLM generates SQL that is executed directly without parameterization or validation.

### Remote code execution

The LLM generates shell commands or code that is executed automatically.

### Malformed data

The LLM generates invalid JSON, XML, or API payloads that cause errors or unsafe behavior downstream.

## Diagram: LLM output handling

```mermaid
flowchart LR
  U[User] --> L[LLM]
  L --> V[Output Validator]
  V --> A[Application / Browser / Database / Executor]

  L -.->|Unsafe path| A
```

## Safe approach

Do not trust LLM output by default.

The LLM output should be treated like untrusted input.

It should be:

- validated
- sanitized
- parsed
- schema-checked
- scoped
- sandboxed
- logged
- approved when necessary

## Defenses

- Validate output format
- Enforce schemas for JSON or structured data
- Sanitize HTML and JavaScript
- Use parameterized queries for SQL
- Do not execute generated code automatically
- Use sandboxes for code execution
- Apply allow-lists
- Limit tool permissions
- Require human approval for sensitive actions
- Log LLM outputs
- Monitor for abnormal patterns

## Checklist

- [ ] LLM output is validated before use
- [ ] Structured output matches an expected schema
- [ ] HTML and scripts are sanitized
- [ ] SQL is parameterized and reviewed
- [ ] Generated code is not auto-executed
- [ ] Code execution happens in a sandbox
- [ ] Tool permissions are limited
- [ ] Sensitive actions require approval
- [ ] LLM outputs are logged
- [ ] Downstream systems do not blindly trust LLM data

[Home](Home) | Previous: [DataAndModelPoisoning](DataAndModelPoisoning) | Next: [ExcessiveAgency](ExcessiveAgency)
