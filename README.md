# ai-system-hardening

Claude Code skill that audits an existing LLM system, or designs a new one, for security, resilience, structured output, observability, cost, and evals.

It returns:

- A map of the request path (input → guards → LLM → validation → output → logs).
- A prioritized checklist (P0–P3), each finding backed by `path:line` evidence.
- Maturity per domain (L0–L4).
- A plan where each task has a model tier (`reasoning` or `fast`), an expected effect, and a way to verify it.

It asks only the decisions the code cannot answer, one at a time, each with a recommended default.

## Install

```bash
git clone https://github.com/juanv87/ai-system-hardening ~/.claude/skills/ai-system-hardening
```

## Use

Ask Claude Code something like "audit the LLM security of this project" or "design a robust LLM pipeline for X".

## Structure

| File | Content |
|------|---------|
| `SKILL.md` | Runtime contract: modes, rules, steps, output |
| `references/controls.md` | Control catalog (SEC, RES, CON, OBS, EVAL) and priority rubric |
| `references/questions.md` | Decision questions with defaults |
| `references/patterns.md` | Implementation patterns |
| `assets/plan-template.md` | Output template |
