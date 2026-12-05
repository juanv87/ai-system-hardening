---
name: ai-system-hardening
description: "Trigger: harden LLM app, AI security audit, prompt injection, guardrails, fallbacks, retries, evals, LLM observability. Audit or design LLM systems and deliver a prioritized checklist and plan."
license: Apache-2.0
metadata:
  author: "local"
  version: "1.0"
---

## Activation Contract

Load when the user wants to build a new LLM-powered system, or audit/improve an existing one, in any of: security (injection, jailbreaks, moderation, PII, tool permissions), resilience (timeouts, retries, fallbacks, rate limits), structured output, observability, cost, or evals.

## Hard Rules

- Mode `audit` is read-only until the user approves the plan. Never edit code while auditing.
- Every audit finding cites evidence as `path:line` (or "absent: searched X"). No evidence, no finding.
- Prioritize only with the rubric in `references/controls.md`. Never by gut feeling.
- Ask one question at a time, each with a recommended default; skip questions the code already answers. Max 6 questions.
- Never hardcode model names or prices in the plan; use tiers (`reasoning`, `fast`) and let the user's config map them.
- Every plan task carries an expected measurable effect and how to verify it. A task with no measurable check is flagged `unverifiable`.
- Look up current SDK/provider docs (Context7 or official docs) before recommending APIs, flags, or limits.

## Decision Gates

| Situation | Mode |
|-----------|------|
| No LLM code yet, or user describes a system to build | `greenfield` |
| Existing code calls an LLM provider or framework | `audit` |
| Both (new feature on existing system) | `audit` first, then greenfield for the new part |

| Finding touches | Plan tier |
|-----------------|-----------|
| Security, data, permissions, contracts, threat-model decisions | `reasoning` writes or reviews |
| Mechanical wiring (config, timeouts, logging fields, tests from a spec) | `fast` writes, `reasoning` spot-checks |
| `fast` task fails its check twice | escalate to `reasoning` |

## Execution Steps

1. Detect the mode, the stack (language, provider SDKs, frameworks), and the entrypoints that reach the LLM.
2. Map the request path: input → pre-guards → prompt build → LLM call → parse/validate → post-guards → output → logs.
3. Ask the decision questions in `references/questions.md` that the code cannot answer. Record answers as `D#`.
4. Walk every control in `references/controls.md` against the request path. Mark each `ok`, `partial`, `missing`, or `n/a` (with reason).
5. Score each non-ok control with the rubric, then sort into P0–P3.
6. Detect the model routing config (agent definitions, CLAUDE.md, settings). If absent, default: current session model = `reasoning` orchestrator, cheapest available subagent model = `fast` executor.
7. Build the plan with `assets/plan-template.md`, using the patterns in `references/patterns.md`. Group tasks into reviewable work units, P0 first.
8. Stop and ask for approval before any implementation.

## Output Contract

Return, in this order, using `assets/plan-template.md`:
1. System map (request path, one line per stage).
2. Decisions `D#` with source (user or default).
3. Prioritized checklist P0→P3 with evidence and maturity per domain (L0–L4).
4. Plan: tasks with tier, files, expected effect, verification command or eval.
5. Open risks and what was not checked.

## References

- `references/controls.md` — control catalog by domain and priority rubric.
- `references/questions.md` — decision questions with defaults.
- `references/patterns.md` — implementation patterns per domain.
- `assets/plan-template.md` — output format for checklist and plan.
