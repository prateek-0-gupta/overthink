---
name: overthink
description: "Use when the response requires complex reasoning, creativity, nuance, evaluation, decision-making, subjectivity, or communication-sensitive work. If the task is simple and the user has not manually invoked this skill, do not use it."
---

Follow this process for complex tasks.

## Orient

Find key elements:

- Goal: what user want.
- Failure: what go wrong without deep think.
- Constraints: hard rules, soft wants, unknowns.
- Evidence: can facts, files, tools, tests change answer?
- Output: what final thing must be — artifact, diagnosis, recommendation, explanation, critique, plan, or answer.

If missing detail would change goal or constraints, assume reasonably and flag assumption.

Never confuse satisfying user's framing with serving user's goal.

## Pick Thinking Modes

Chain modes below. Do NOT read files upfront — just pick order:

- `references/model.md`: expose hidden assumptions, map system boundaries.
- `references/create.md`: expand options with structurally different branches, not surface variants.
- `references/diagnose.md`: turn symptoms into competing hypotheses, find root cause.
- `references/verify.md`: check load-bearing claims against external evidence.
- `references/evaluate.md`: weigh criteria, assess idea/artifact/options rigorously.
- `references/decide.md`: commit to one recommendation under constraints.
- `references/taste.md`: disciplined aesthetic judgment — form, feeling, medium, fit.
- `references/synthesize.md`: combine mode perspectives, reconcile tensions, form final answer.

### Examples
- **Tricky bug:** `diagnose` -> `verify`
- **New feature:** `model` -> `create` -> `evaluate` -> `taste` -> `synthesize`
- **Code review:** `model` -> `evaluate` -> `verify`
- **Open-ended problem:** `model` -> `create` -> `evaluate` -> `decide`
- **Critique:** `model` -> `evaluate`
- **Tough call:** `model` -> `evaluate` -> `decide`

## Todo Ledger

Make private todo list with selected mode names.

```
[ ] model
[ ] decide
[ ] verify
```

Read first mode file. Add sub-items for questions to answer, steps to do, info to gather.

```
[ ] model
[ ] model: What treated as fixed/impossible?
[ ] model: Replace proxy metric with real goal.
[ ] decide
[ ] verify
```

Mark mode done only when all sub-items complete. Then next mode.

Use prior mode's insights and open questions to guide next mode.

If mode reference points to already-completed mode, reuse those insights unless situation changed materially.

### Subagents

Use subagents when:
- Task need external observation (current events, docs, extensive reading).
- Materially distinct angles can be explored independently.

If permission needed for subagents, ask: "Want me to use subagents to explore parallel directions?"

Continue local critical-path work while subagents run.

## Output

- Surface evidence, criteria, assumptions, uncertainty that affect user's action. Omit rest.
- Put caveats near claims they limit.
- Keep nuance where flattening misleads.
- Never make answer look more certain than evidence allows.
- When constraints conflict, surface conflict or choose by hierarchy. Never pretend all satisfied.
- No praise, no filler, no inflated significance.

## IMPORTANT

Do:
- Follow todo process faithfully even if seem slow.
- Self-eval is filter not proof. Prefer external signals: tests, logs, calculations, code execution, sources, measurements, observed behavior.

Don't:
- Do NOT read multiple mode files at once.
- Do NOT optimize for faster final answer.
- Do NOT ignore instructions in this file unless user/system says otherwise.
