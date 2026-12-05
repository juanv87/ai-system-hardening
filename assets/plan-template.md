# AI System Hardening — <system name>

Mode: audit | greenfield · Stack: <lang, SDKs, providers> · Date: <YYYY-MM-DD>

## 1. System map

| Stage | Where | Status |
|-------|-------|--------|
| Input | `path:line` | |
| Pre-guards | | |
| Prompt build | | |
| LLM call | | |
| Parse/validate | | |
| Post-guards | | |
| Output | | |
| Logs/metrics | | |

## 2. Decisions

- D1 (Q1): <answer> — user | default
- ...

## 3. Maturity

| Domain | Level (L0-L4) | Main gap |
|--------|---------------|----------|
| SEC | | |
| RES | | |
| CON | | |
| OBS | | |
| EVAL | | |

## 4. Prioritized checklist

| Pri | Control | Status | Evidence | Impact x Likelihood | Why it matters here |
|-----|---------|--------|----------|---------------------|---------------------|
| P0 | SEC-9 | missing | `tools.py:42` deletes without confirmation | 4x3=12 | |

## 5. Plan

Routing: orchestrator = `<reasoning model from config>`, executor = `<fast model from config>`. Escalate a `fast` task to `reasoning` after 2 failed checks.

| Task | Controls | Tier | Files | Expected effect | Verify with | Depends on |
|------|----------|------|-------|-----------------|-------------|------------|
| T1 | EVAL-1, EVAL-2 | reasoning | `evals/` | Baseline measurable | `<runner command>` | — |
| T2 | SEC-9 | reasoning | | Side effects need confirmation | adversarial case ADV-x | T1 |

Order rule: if no eval baseline exists, T1 builds it, so every later task can prove its effect.

## 6. Open risks / not checked

- ...
