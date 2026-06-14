# LOOP.md — Autonomous build playbook for Vambora

> This file is the standing instruction for `/loop`. Each loop iteration is a **cold start**:
> it has no memory of the previous one. Everything needed to do exactly one safe, verifiable
> unit of work is here. Read it top to bottom every iteration.

## The job of ONE iteration

1. **Orient.** Read `VAMBORA_BRIEFING.md` and `implementation_plan.md` §0–6 (the binding
   constraints). If this is a git repo, also `git log --oneline -10` to confirm real state.
2. **Find the cursor.** In `implementation_plan.md` §7, locate the **first unchecked `[ ]` task**
   in the lowest-numbered phase. That is the only task you work this iteration.
3. **Do exactly that one task.** Obey every guardrail in §0.3. Never invent schema (§0.3 #2) —
   if the task needs something not in §6, STOP (see Stop conditions).
4. **Verify against its `AC:`.** The task is done only when its acceptance criterion is
   objectively true. Run `flutter analyze` / `flutter test` / the relevant build when applicable.
5. **Record progress.** Edit the task's `[ ]` → `[x]` in §7. If the task completes a phase,
   run the **Phase Gate**; only if green, add the `Phase N: <name>` commit (once the repo exists).
6. **Stop and report.** End the iteration with a 3-line status: what you did, AC result (pass/fail),
   and the next unchecked task. Do not start the next task in the same iteration unless it is
   trivial and unblocked.

## Stop the loop and ask the human when:

- The next task is tagged **`[HUMAN]`** → do the code/config part you can, write the manual steps
  into `/docs/SETUP.md`, insert a clearly-marked stub (§0.3 #3), then **stop and surface it**.
  Do NOT fabricate keys, accounts, or external resources.
- A **Phase Gate fails** (red `analyze`/`test`/build). Report the failure; never advance on red.
- The task needs schema/decisions **not** in §6 / §0 → propose the addition and stop.
- Anything **irreversible or outward-facing** is required (publishing, paid signups, sending real
  SMS beyond the one sanctioned test, force-pushing, deleting files you didn't create).
- **3 consecutive iterations** make no checkbox progress → stop; something is wrong.

## Never (autonomy guardrails)

- Never commit/push unless the plan's per-phase commit step calls for it and the gate is green.
- Never log PII or precise coordinates (§0.3 #9). Never put secrets in code or git (§0.3 #6).
- Never skip a task's AC to "keep moving." Slow and verified beats fast and red.

## One-line status format to end every iteration

```
DID: <task #> — <one line>   AC: pass|fail (<why if fail>)   NEXT: <task #> — <title>
```
