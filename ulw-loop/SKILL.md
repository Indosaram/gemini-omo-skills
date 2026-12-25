---
name: ulw-loop
description: Goal-like ultrawork execution loop ported from mhc/omo to Gemini Task and Gemination Pro. Decomposes work into checkpointed, evidence-bound goals with persistent .omo/ulw-loop state, git worktree isolation, parallel BlackGemini independent main-session workers, tree-bound evidence, and independent verification. Use when the user asks for ulw-loop, a goal loop, checkpointed long-running delivery, iterative verification until done, or durable multi-phase execution.
---
# ulw-loop

Execute a goal-like ultrawork loop that decomposes work into systematic, checkpointed, evidence-bound phases and runs until the binding `WHEN TO STOP` condition holds with real-surface proof. This skill ports `mhc/omo`'s `ulw-loop` to Gemini Task, Gemination Pro, and BlackGemini independent main-session workers.

## Local References (Gemination Pro)

Read the full doctrine on demand from your local Mac via Gemination Pro (`read_file`) when a phase needs deeper guidance:

- `/Users/indo/code/project/gemini-omo-skills/ulw-loop/references/define-goal.md` (goal quality bar, quantitative criteria, repair of weak goals)
- `/Users/indo/code/project/gemini-omo-skills/ulw-loop/references/full-workflow.md` (phase lifecycle, steering, quality gates, compaction recovery)

## Worker Spawning Policy (Canonical Pointer)

Follow `/Users/indo/code/project/gemini-omo-skills/shared/worker-spawning-policy.md` as the single canonical worker policy (read via Gemination Pro `read_file` when spawning). Key invariants:

- **Independent main sessions first**: Always spawn BlackGemini independent main-session workers (BlackGemini MCP `blackgemini_worker_*`, or local REST API via `~/Library/Application Support/ai.dopamine.blackgemini/local-api.json` with `chatMode: "태스크"`, `mentions: ["gemination"]`). Fall back to native `invoke_subagent` ONLY when BlackGemini API/MCP is unreachable (`GET <baseUrl>/health` fails) or explicitly requested.
- **Tiered `timeoutMs`**: `300000` (5 min) for explore, read-only, or quick verification workers; `600000`–`900000` (10–15 min) for implementation, test, and build goals (`900000` for heavy Rust/Cargo or full-suite builds).
- **Waiting & cleanup**: Wait via `blackgemini_worker_wait` or a single `start_process` + `wait_process` waiter (never `sleep` loops), stop timed-out/orphaned workers via `blackgemini_worker_stop` / `POST /api/workers/<id>/stop`, clean up background processes with `stop_process`, and keep local API credentials out of stdout, logs, and chat.

## Operational Guardrails

- **Inventory-First & Ground-Truth Gate**: Before defining goals, editing files, or marking a goal complete, inventory actual repo files, configs, git state, and live runtime observables directly from disk and tool output—never from memory or stale summaries. Re-verify ground truth at the current tree hash before closing any criterion.
- **Git `origin/main` Preflight & Dirty-Main Check**: Before creating a goal worktree, run `git fetch origin`, inspect `git status --short`, and check `git rev-list --left-right --count HEAD...origin/main`. Never overwrite or mutate uncommitted changes in a dirty `main` checkout; branch goal worktrees from a clean verified integration base.
- **Long/Polluted-Session Handoff Trigger**: If a loop session reaches 15+ turns, accumulates repeated tool/edit rejections, or experiences compaction drift, checkpoint `.omo/ulw-loop/<run-id>/goals.json`, `ledger.jsonl`, `artifacts/planner/task.md`, and Gemination Pro `work_context`, and hand off cleanly to a fresh session.
- **Gemination Tooling Guardrails**:
  - **No `/tmp/...` for QA screenshots or evidence**: Store all QA screenshots, captures, and logs inside `.omo/ulw-loop/<run-id>/evidence/` (never `/tmp/...`) so Gemination Pro `read_image` and `read_file` can inspect them directly.
  - **Long-running commands (>30s)**: Mandate `start_process` + `wait_process` for any build, test suite, SSH operation, or wave waiter expected to exceed 30s (never synchronous `run_command`), and always terminate finished/timed-out/aborted processes with `stop_process` (verify via `list_processes`).
  - **Repo-specific Rust/build-host verification**: Verify actual `Cargo.toml`, `package.json` scripts, `#[cfg(...)]` platform gates, and local build-host toolchain before executing Rust/Cargo, Tauri, or native builds.
- **No External Anonymous File Hosts**: Never upload screenshots, logs, diffs, or evidence to external anonymous file hosts (`0x0.st`, `catbox.moe`, `transfer.sh`, `file.io`, public pastebins, etc.). Keep all evidence local under `.omo/`.

## Gemini Task + Gemination Pro Mapping

| mhc / omo reference | BlackGemini + Gemination Pro equivalent |
| --- | --- |
| `mhc ulw-loop <subcommand> --json` | Persistent state files under `.omo/ulw-loop/<run-id>/` (`goals.json`, `ledger.jsonl`, `evidence/`) managed via Gemination Pro |
| `create_goal` / `get_goal` / `update_goal` | Aggregate objective header in `.omo/ulw-loop/<run-id>/goals.json`, mirrored to `artifacts/planner/task.md` and Gemination Pro `work_context` |
| `task(...)` / `workflow` fan-out | **Primary**: `blackgemini_worker_spawn` / `POST /api/workers/spawn` across accounts with tiered `timeoutMs`. **Fallback**: `invoke_subagent` only if BlackGemini API is unreachable |
| `task_send(...)` / `task_output` | `blackgemini_worker_wait` / `POST /api/workers/<id>/wait` via `start_process` + `wait_process` + `stop_process` (for fallback `invoke_subagent`, end turn and inspect on wakeup) |
| Stop Hook continuation | BlackGemini host loop controller automatically feeds continuation turns while the pane's `ulwLoop` is active until `<ulw-loop-complete>` or `<ulw-loop-blocked>...</ulw-loop-blocked>` is emitted |

When `ultrawork` accompanies this skill, this contract owns goal state and `.omo/ulw-loop/<run-id>/ledger.jsonl` acts as the durable notepad. Do not create a second notepad.

## BlackGemini Host Loop Protocol (Deterministic Stop Signals)

When running inside BlackGemini with `@ulw-loop`, the host app automatically feeds the next continuation turn whenever you finish a turn without a termination marker:

- **Do NOT emit `<ulw-loop-complete>` early**: Only emit `<ulw-loop-complete>` on its own standalone line (outside any code block) once the aggregate `WHEN TO STOP` condition holds with real-surface evidence and cleanup receipts verified at the current tree hash.
- **Explicit blocker pause**: If you hit a genuine owner-decision requirement or repeated impasse that requires user input, emit `<ulw-loop-blocked>concise reason</ulw-loop-blocked>` on its own line (outside code blocks) so BlackGemini pauses the loop and notifies the user.
- **Mid-loop turns**: On intermediate checkpoints or phase completions where goals remain, simply report concise progress and stop the turn—BlackGemini will automatically send the next continuation turn to keep the loop running.

## Run Contract

1. **Initialize or resume loop state + inventory**: Check `.omo/ulw-loop/` in the target repo root via Gemination Pro and run an inventory-first ground-truth check of the repo. If an active run exists for the same intent, read `goals.json` and `ledger.jsonl` first and resume from the current goal without re-planning. Otherwise create `.omo/ulw-loop/<run-id>/` (`goals.json`, `ledger.jsonl`, `evidence/`), where `<run-id>` is `<slug>-<YYYYMMDD-HHMM>`.
2. **Define the aggregate objective and goals**: Shape the objective and every goal using the 5-point quality bar from `/Users/indo/code/project/gemini-omo-skills/ulw-loop/references/define-goal.md`:
   - **Outcome**: one concrete sentence stating what will be TRUE when done (never an activity).
   - **Deliverables**: literal files, endpoints, packages, or UI surfaces.
   - **Success criteria**: tier-sized (`LIGHT`: 1-2 criteria; `HEAVY`: 3+ covering happy path, edge, adjacent regression, adversarial risk). Each criterion MUST name a binary pass condition, an exact runnable scenario, and an evidence artifact path under `.omo/ulw-loop/<run-id>/evidence/`.
   - **Scope bounds**: user constraints verbatim plus `assumed: <constraint> - <rationale>, <reversible?>` for any silent forks. Ask at most ONE narrow question only for genuine owner-decisions (irreversible, destructive, paid spend, or cross-cutting product choice).
   - **WHEN TO STOP**: one binding line stating the exact observable state that ends the loop.
3. **Mirror live todos**: Copy every goal and atomic step into `artifacts/planner/task.md`, keeping exactly one active item `[/]` per lane and flipping states immediately on transition. Save `<run-id>` and active goal in Gemination Pro `work_context`.
4. **Execute each goal as a checkpointed phase**:
   - **Git preflight & isolation**: Run `git fetch origin`, check `git status --short` and `HEAD...origin/main`, leave any dirty `main` checkout untouched, and for multi-file or multi-phase repo work create a goal worktree off the clean integration base (`git worktree add <repo>-wt/<run-id>-<goal-id> -b <branch> <base>`).
   - **Parallelism vs. Team decision (decide once per goal)**: Default to parallel BlackGemini independent main-session workers on disjoint files. Use isolated per-worker worktrees only when scopes genuinely overlap AND running concurrently finishes sooner. For a single small cohesive unit, execute directly or via one focused worker session.
   - **Worker brief**: Every worker `prompt` starts with `TASK:` and specifies `ROLE / RIGOR`, `WORKTREE PATH`, `DELIVERABLE`, `SCOPE`, `VERIFY` (automated tests + one real-surface Manual-QA channel + cleanup receipt), and `STOP WHEN`, with `chatMode: "태스크"`, `mentions: ["gemination"]`, and tiered `timeoutMs`.
   - **Tree-bound evidence**: Record every criterion's PASS/FAIL/BLOCKED result in `.omo/ulw-loop/<run-id>/ledger.jsonl` with the artifact path, cleanup receipt, worker `conversationId`, and current tree hash (`git rev-parse --short "HEAD^{tree}"`). If tracked files change later, re-run verification at the new tree and re-record; never relabel stale evidence.
   - **Independent verification gate**: For `HEAVY` goals (or multi-worker goals), spawn a fresh BlackGemini verifier worker session that did not implement the change to confirm criteria, re-run tests, check real-surface evidence, and verify cleanup before marking the goal `complete`.
   - **Checkpoint & land**: Once every criterion for the goal passes with captured evidence and cleanup receipts, commit atomically matching repo `git log` style, land the worktree back onto the integration base (direct merge or PR per repo workflow), update `goals.json` (`status: "complete"`) and `ledger.jsonl`, and immediately advance to the next eligible goal.
5. **Stop rule**: Stop immediately the moment the aggregate `WHEN TO STOP` line holds with verified evidence and cleanup receipts in hand. If the same blocker or failure repeats twice consecutively with no new signal, record `status: "blocked"` in `ledger.jsonl`, surface what was tried, and ask the user before retrying.

## Non-Negotiables

- Never treat unit tests alone, `--dry-run`, or "looks right" as proof; every criterion requires real-surface observable evidence (HTTP `curl -i`, live CLI stdout/DB diff, real browser verification, or desktop app capture saved under `.omo/ulw-loop/<run-id>/evidence/`).
- Never skip paired cleanup: tear down every spawned process (`stop_process`), bound port, temp file, browser session, worker session, or worktree and record a one-line cleanup receipt in `ledger.jsonl`.
- Never fall back to native `invoke_subagent` while BlackGemini's local API/MCP is healthy; keep local API credentials out of stdout, logs, and chat.
- Never poll in a `sleep` loop; use `blackgemini_worker_wait` or `start_process` + `wait_process` + `stop_process`.
- Never save QA screenshots to `/tmp/...` or upload artifacts to external anonymous file hosts (`0x0.st`, `catbox.moe`, etc.).
- After any context compaction, re-read `.omo/ulw-loop/<run-id>/goals.json` and `ledger.jsonl` first before taking any action.
- Output a concise final handoff with the outcome, goal/criterion evidence checklist, `.omo/ulw-loop/<run-id>/` path, cleanup receipts, and atomic commit list.

## Gotchas

- Do not invent numeric iteration caps, token budgets, or deadlines the user did not state; loop until `WHEN TO STOP` holds or a genuine repeated impasse occurs.
- Never overwrite a completed run's state for unrelated new work; create a fresh `<run-id>` directory under `.omo/ulw-loop/`.
- Pass full file paths, worktree paths, and constraints up front to every spawned worker session.
