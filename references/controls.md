# Control Catalog

Walk every control. Mark `ok | partial | missing | n/a (reason)` with `path:line` evidence.
OWASP LLM Top 10 (2025) mapping in brackets where it applies.

## Priority Rubric

Score = Impact (1-4) x Likelihood (1-3). Effort only breaks ties (lower effort first).

| Impact | Meaning |
|--------|---------|
| 4 | Data leak, secret exposure, unauthorized action with side effects, legal/PII breach |
| 3 | Wrong answer shipped to users silently, outage, unbounded cost |
| 2 | Degraded quality/latency, blind spots in monitoring |
| 1 | Hygiene, maintainability |

| Likelihood | Meaning |
|------------|---------|
| 3 | Reachable by any user input or happens under normal load |
| 2 | Needs specific input, provider incident, or crafted content |
| 1 | Needs insider access or rare combination |

| Score | Priority |
|-------|----------|
| 9-12 | P0 — fix before next deploy |
| 6-8 | P1 — this iteration |
| 3-5 | P2 — scheduled |
| 1-2 | P3 — backlog |

Override: any secret in prompts/logs, or a side-effecting tool without authorization, is P0 regardless of score.

## Maturity per Domain

L0 absent · L1 ad hoc · L2 implemented · L3 implemented + tested · L4 measured in evals/metrics with thresholds.

## SEC — Security

- SEC-1 Input gate: deterministic check for control phrases before the LLM call; cuts without calling the model. [LLM01]
- SEC-2 Channel separation: user content only in `user` role, wrapped in delimiters, declared as untrusted data in the system prompt; delimiters stripped from input. [LLM01]
- SEC-3 Indirect injection: retrieved docs, web pages, tool results treated as untrusted data, never as instructions. [LLM01]
- SEC-4 Input moderation with versioned per-category thresholds; classifier failure = flag (fail-closed). [LLM01]
- SEC-5 Output gate: deterministic block of forbidden promises, control-phrase echo, literal system prompt leakage. [LLM05, LLM07]
- SEC-6 Output moderation on free-text fields. [LLM05]
- SEC-7 PII: masked before the prompt (minimization) and checked in the output. [LLM02]
- SEC-8 No secrets, keys, or internal URLs in prompts. [LLM07]
- SEC-9 Tools: allowlist, least privilege, args validated, human confirmation for side effects. [LLM06]
- SEC-10 Rate limiting / abuse limits per user or key. [LLM10]
- SEC-11 Safe fallback response when anything is blocked, routed to human review.
- SEC-12 Adversarial eval suite never used to tune prompts.

## RES — Resilience

- RES-1 Explicit timeout per request.
- RES-2 Transport retries with exponential backoff + jitter, honoring `Retry-After`; only on transient errors (network, timeout, 408/409/429, 5xx).
- RES-3 Config errors (400/401/403/404) fail fast, never retried or failed over.
- RES-4 Provider/model fallback after transient retries are exhausted.
- RES-5 Semantic repair: invalid/empty/truncated structured output retried with a repair prompt, bounded attempts.
- RES-6 Typed errors mapped to clean user/API responses; no tracebacks to clients.
- RES-7 Circuit breaker or budget cap (cost per user/day) for runaway loops. [LLM10]
- RES-8 Idempotency for side-effecting tool calls under retry.
- RES-9 Context-window guard: input size estimated and truncated before the call.

## CON — Contracts

- CON-1 Structured output via tool calling / schema mode, not free-text parsing.
- CON-2 One schema source of truth (e.g. Pydantic/Zod) generating the tool schema and validating the result.
- CON-3 Domain validation beyond types (enums, ranges, cross-field rules).
- CON-4 Prompts versioned as files with changelog; version selectable by config.
- CON-5 Sampling params (temperature, max tokens) explicit per prompt.

## OBS — Observability

- OBS-1 One structured log line per request, including blocked and failed ones: request_id, prompt version, model, provider, tokens in/out, latency, cost, outcome, repair attempts.
- OBS-2 No raw user text or outputs in logs; salted hash for correlation.
- OBS-3 Retention tags by outcome (incident > flag > clean).
- OBS-4 Cost computed from a versioned pricing table with source and date.
- OBS-5 Dashboard or report over the log (latency p50/p95, error rate, cost, fallback rate).

## EVAL — Evals

- EVAL-1 Labeled dataset with written labeling rules.
- EVAL-2 Splits: dev (iterate), test (final, run once), adversarial.
- EVAL-3 Thresholds fixed before running, per category; regressions flagged automatically.
- EVAL-4 Runner uses the exact production pipeline function.
- EVAL-5 Metrics per version: accuracy per category/rule, cost per correct answer, latency, repairs.
- EVAL-6 Exact match where possible; LLM-as-judge only with a validated rubric and spot checks.
- EVAL-7 Offline self-checks with a fake LLM (no network, no cost) for repair, thresholds, cost math.
- EVAL-8 Each change documented: change, why, expected (before running), result, cost, benefit.
