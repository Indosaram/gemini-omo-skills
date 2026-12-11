---
name: ulw-loop
description: Goal-like ultrawork execution loop ported from mhc/omo to Gemini Task and Gemination Pro. Decomposes work into checkpointed, evidence-bound goals with persistent .omo/ulw-loop state, git worktree isolation, parallel subagents, tree-bound evidence, and independent verification. Use when the user asks for ulw-loop, a goal loop, checkpointed long-running delivery, iterative verification until done, or durable multi-phase execution.
---
# ulw-loop

Execute a goal-like ultrawork loop that decomposes work into systematic, checkpointed, evidence-bound phases and runs until the binding `WHEN TO STOP` condition holds with real-surface proof. This skill ports `mhc/omo`'s `ulw-loop` to Gemini Task and Gemination Pro.

## References

Read the full doctrine on demand when a phase needs deeper guidance:

- `references/define-goal.md` (goal quality bar, quantitative criteria, repair of weak goals)
- `references/full-workflow.md` (phase lifecycle, steering, quality gates, compaction recovery)

## Gemini Task + Gemination Pro Mapping

Because Gemini Task has no Stop Hook or live `mhc` session env (`PI_SESSION_ID`), map every `mhc/omo` primitive directly to Gemini Task + Gemination Pro:

| mhc / omo reference | Gemini Task + Gemination Pro equivalent |
| --- | --- |
| `mhc ulw-loop <subcommand> --json` | Persistent state files under `.omo/ulw-loop/<run-id>/` (`goals.json`, `ledger.jsonl`, `evidence/`) managed via Gemination Pro |
| `create_goal` / `get_goal` / `update_goal` | Aggregate objective header in `.omo/ulw-loop/<run-id>/goals.json`, mirrored to `artifacts/planner/task.md` and Gemination Pro `work_context` |
| `task(...)` / `workflow` fan-out | `invoke_subagent` parallel burst (depth-1 only; paste exact paths, worktree, and criteria up front) |
| `task_send(...)` / `task_output` | `send_message` for steering; end turn after spawning and inspect on wakeup with `conversations:list` (`only_return_subagents: true`) and `conversations:read` |
| Stop Hook continuation | Wakeup-driven orchestration: keep the next eligible goal/wave dispatched before ending a turn until `WHEN TO STOP` holds |

When `ultrawork` accompanies this skill, this contract owns goal state and `.omo/ulw-loop/<run-id>/ledger.jsonl` acts as the durable notepad. Do not create a second notepad.

## Run Contract

1. **Initialize or resume loop state**: Check `.omo/ulw-loop/` in the target repo root via Gemination Pro. If an active run exists for the same intent, read `goals.json` and `ledger.jsonl` first and resume from the current goal without re-planning. Otherwise create `.omo/ulw-loop/<run-id>/` (`goals.json`, `ledger.jsonl`, `evidence/`), where `<run-id>` is `<slug>-<YYYYMMDD-HHMM>`.
2. **Define the aggregate objective and goals**: Shape the objective and every goal using the 5-point quality bar from `define-goal.md`:
   - **Outcome**: one concrete sentence stating what will be TRUE when done (never an activity).
   - **Deliverables**: literal files, endpoints, packages, or UI surfaces.
   - **Success criteria**: tier-sized (`LIGHT`: 1-2 criteria; `HEAVY`: 3+ covering happy path, edge, adjacent regression, adversarial risk). Each criterion MUST name a binary pass condition, an exact runnable scenario, and an evidence artifact path.
   - **Scope bounds**: user constraints verbatim plus `assumed: <constraint> - <rationale>, <reversible?>` for any silent forks. Ask at most ONE narrow question only for genuine owner-decisions (irreversible, destructive, paid spend, or cross-cutting product choice).
   - **WHEN TO STOP**: one binding line stating the exact observable state that ends the loop.
3. **Mirror live todos**: Copy every goal and atomic step into `artifacts/planner/task.md`, keeping exactly one active item `[/]` per lane and flipping states immediately on transition. Save `<run-id>` and active goal in Gemination Pro `work_context`.
4. **Execute each goal as a checkpointed phase**:
   - **Isolation**: For multi-file or multi-phase repo work, create a goal worktree off the integration base (`git worktree add <repo>-wt/<run-id>-<goal-id> -b <branch> <base>`).
   - **Parallelism vs. Team decision (decide once per goal)**: Default to solo execution with parallel background `invoke_subagent` workers on disjoint files. Use isolated per-worker worktrees with parent relay (`send_message`) only when scopes genuinely overlap AND running concurrently finishes sooner. For a single small cohesive unit, execute directly or via one focused subagent.
   - **Subagent brief**: Every `invoke_subagent` prompt starts with `TASK:` and specifies `ROLE / RIGOR`, `WORKTREE PATH`, `DELIVERABLE`, `SCOPE`, `VERIFY` (automated tests + one real-surface Manual-QA channel + cleanup receipt), and `STOP WHEN`.
   - **Tree-bound evidence**: Record every criterion's PASS/FAIL/BLOCKED result in `.omo/ulw-loop/<run-id>/ledger.jsonl` with the artifact path, cleanup receipt, and current tree hash (`git rev-parse --short "HEAD^{tree}"`). If tracked files change later, re-run verification at the new tree and re-record; never relabel stale evidence.
   - **Independent verification gate**: For `HEAVY` goals (or multi-worker goals), spawn a fresh verifier subagent that did not implement the change to confirm criteria, re-run tests, check real-surface evidence, and verify cleanup before marking the goal `complete`.
   - **Checkpoint & land**: Once every criterion for the goal passes with captured evidence and cleanup receipts, commit atomically matching repo `git log` style, land the worktree back onto the integration base (direct merge or PR per repo workflow), update `goals.json` (`status: "complete"`) and `ledger.jsonl`, and immediately advance to the next eligible goal.
5. **Stop rule**: Stop immediately the moment the aggregate `WHEN TO STOP` line holds with verified evidence and cleanup receipts in hand. If the same blocker or failure repeats twice consecutively with no new signal, record `status: "blocked"` in `ledger.jsonl`, surface what was tried, and ask the user before retrying.

## Non-Negotiables

- Never treat unit tests alone, `--dry-run`, or "looks right" as proof; every criterion requires real-surface observable evidence (HTTP `curl -i`, live CLI stdout/DB diff, real browser verification, or desktop app capture).
- Never skip paired cleanup: tear down every spawned process, bound port, temp file, browser session, or worktree and record a one-line cleanup receipt in `ledger.jsonl`.
- Never poll `conversations:list` in a loop or `sleep` while waiting for subagents; end the turn and let completion wakeups drive the next loop iteration.
- After any context compaction, re-read `.omo/ulw-loop/<run-id>/goals.json` and `ledger.jsonl` first before taking any action.
- Output a concise final handoff with the outcome, goal/criterion evidence checklist, `.omo/ulw-loop/<run-id>/` path, cleanup receipts, and atomic commit list.

## Gotchas

- Do not invent numeric iteration caps, token budgets, or deadlines the user did not state; loop until `WHEN TO STOP` holds or a genuine repeated impasse occurs.
- Never overwrite a completed run's state for unrelated new work; create a fresh `<run-id>` directory under `.omo/ulw-loop/`.
- Subagents are depth-1 only and cannot spawn nested subagents; gather shared repo context in the parent before dispatching workers.
