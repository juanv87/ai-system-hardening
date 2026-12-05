# Decision Questions

Ask one at a time, only when the code does not answer it. Always state the recommended default. Record as `D#: answer (user|default)`.

| # | Question | Recommended default | Changes |
|---|----------|---------------------|---------|
| Q1 | Who sends input: authenticated internal users, customers, or anonymous public? | customers | Likelihood scores, SEC-1/SEC-10 priority |
| Q2 | Can the LLM trigger side effects (tools that write, pay, email, delete)? | no | SEC-9, RES-8 become P0 if yes |
| Q3 | Does untrusted external content enter the context (RAG, web, files, emails)? | no | SEC-3 priority |
| Q4 | Is there PII or regulated data (health, finance, minors)? Which jurisdiction? | PII yes, no special regulation | SEC-7, OBS-2, OBS-3 |
| Q5 | Budget and SLO: max cost per request/month and target p95 latency? | p95 < 5 s, cost tracked but uncapped | RES-7, layer trade-offs (each guard adds latency) |
| Q6 | Fail mode when a guard or provider fails: block (safe response) or degrade (answer with warning)? | block (fail-closed) | SEC-4, SEC-11, RES-4 |

Greenfield adds, before Q1:
- G1: What does the system do, and what is the exact output contract? (default: derive a schema from the described output)
- G2: Primary provider and acceptable fallback provider? (default: user's existing provider, no fallback)
