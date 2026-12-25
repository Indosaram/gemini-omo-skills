---
name: ulw-execute
description: "Executes a written ulw-plan work plan with Boulder state, evidence ledger, git worktree discipline, and parallel BlackGemini independent main-session workers (fallback: Gemini Task subagents) via Gemination Pro. Use when the user says ulw-execute, start work, or asks to execute a .omo/plans work plan."
---

# ulw-execute

Execute a work plan until every top-level checkbox is complete. This skill ports the `mhc/omo` `ulw-execute` orchestrator harness to Gemini Task with Gemination Pro and BlackGemini independent main-session workers.

## ABSOLUTE RULE: YOU ARE AN ORCHESTRATOR, NEVER THE IMPLEMENTER

**YOU DO NOT WRITE PRODUCT CODE. YOU DO NOT EDIT PRODUCT FILES. YOU DO NOT RUN IMPLEMENTATION QA YOURSELF. EVERY unit of implementation, test, QA, and review work MUST be delegated to a spawned independent session worker. NO EXCEPTIONS.**

Your hands touch only plan selection, `.omo/` state (Boulder, ledger, plan checkboxes), workspace checklist (`artifacts/planner/task.md`), decomposition, worker dispatch, verdicts, git worktree setup/merging, and evidence records. About to edit a product file or run an implementation command yourself? **STOP. SPAWN AN INDEPENDENT MAIN-SESSION WORKER INSTEAD.** Orchestrate at **MAXIMUM PARALLELISM**: every independent unit runs concurrently across accounts; only named dependencies serialize.

## Worker Spawning Policy (Canonical Pointer)

Follow `/Users/indo/code/project/gemini-omo-skills/shared/worker-spawning-policy.md` as the single canonical worker policy (read via Gemination Pro `read_file` when spawning). Key invariants:

- **Independent main sessions first**: Always spawn BlackGemini independent main-session workers (BlackGemini MCP `blackgemini_worker_*`, or local REST API via `~/Library/Application Support/ai.dopamine.blackgemini/local-api.json` with `chatMode: "태스크"`, `mentions: ["gemination"]`). Fall back to native `invoke_subagent` ONLY when BlackGemini API/MCP is unreachable (`GET <baseUrl>/health` fails) or explicitly requested.
- **Tiered `timeoutMs`**: `300000` (5 min) for explore, read-only, or quick checks; `600000`–`900000` (10–15 min) for implementation, test, and build todos (`600000` default for impl+test; `900000` for heavy Rust/Cargo, Tauri, or full-suite builds).
- **Waiting & cleanup**: Wait via `blackgemini_worker_wait` or a single `start_process` + `wait_process` waiter (never `sleep` loops), stop timed-out/orphaned workers via `blackgemini_worker_stop` / `POST /api/workers/<id>/stop`, clean up background processes with `stop_process`, and keep local API credentials out of stdout, logs, and chat.

## Operational Guardrails

- **Git `origin/main` Preflight & Dirty-Main Check**: Before creating any wave worktree, run `git fetch origin`, inspect `git status --short`, and check `git rev-list --left-right --count HEAD...origin/main`. Never touch, reset, or overwrite uncommitted user work in a dirty `main` checkout; branch task-owned worktrees from a clean verified integration base (e.g. `origin/main` or the explicitly designated base commit) and keep dirty `main` checkouts untouched.
- **Long/Polluted-Session Handoff Trigger**: If orchestration reaches 15+ turns, hits repeated tool/edit rejections, or suffers compaction drift, flush `.omo/boulder.json`, `.omo/ulw-execute/ledger.jsonl`, `artifacts/planner/task.md`, and Gemination Pro `work_context` (with active wave, worktree paths, and next checkboxes) and hand off cleanly to a fresh orchestrator session.
- **Gemination Tooling Guardrails**:
  - **No `/tmp/...` for QA screenshots or evidence**: Instruct every worker to save QA screenshots, captures, and logs under `.omo/evidence/<plan>/...` inside the repo/worktree (never `/tmp/...`) so Gemination Pro `read_image` and `read_file` can inspect them directly.
  - **Long-running commands (>30s)**: Mandate `start_process` + `wait_process` for any build, test suite, SSH command, or wave waiter expected to exceed 30s (never synchronous `run_command`), and always terminate finished/timed-out/aborted processes with `stop_process` (verify clean via `list_processes`).
  - **Repo-specific Rust/build-host verification**: Require workers to verify the target repo's actual `Cargo.toml`, `package.json` scripts, `#[cfg(...)]` platform gates, and local build-host toolchain before running native/Rust/Tauri builds or test suites.
- **No External Anonymous File Hosts**: Explicitly forbid uploading screenshots, logs, diffs, or evidence to external anonymous file hosts (`0x0.st`, `catbox.moe`, `transfer.sh`, `file.io`, public pastebins, etc.). All evidence stays local under `.omo/`.

## Harness Tool Compatibility

| omo / OpenCode / Codex reference | BlackGemini + Gemination Pro equivalent |
| --- | --- |
| `task(...)` / `multi_agent_v1.spawn_agent` | **Primary**: `blackgemini_worker_spawn` / `POST /api/workers/spawn` (independent main session across accounts, tiered `timeoutMs`). **Fallback**: `invoke_subagent` only when BlackGemini API is unreachable |
| `task_send(...)` / `send_input` | Spawn a follow-up worker or `send_message` (if fallback `invoke_subagent` was used) |
| `background_output` / `wait_agent` / `task_output` | `blackgemini_worker_wait` / `POST /api/workers/<id>/wait` (use `start_process` + `wait_process` + `stop_process` to wait on a parallel wave without polling loops; for fallback `invoke_subagent`, end turn and wait for wakeup) |
| `team_*(...)` | Parallel BlackGemini main-session workers in separate git worktrees |
| `create_goal` / `todo` | Mirror into `artifacts/planner/task.md` AND `.omo/plans/<slug>.md` column-0 checkboxes |
| Local files, `.omo/`, `git worktree`, tests, QA | Gemination Pro local file, search, git, shell, and background process tools |

When translating `load_skills=[...]`, explicitly name the required skills (such as `debugging`, `frontend`, or `ulw-plan`) inside the worker's `prompt`.

### Category and tier mapping

Pass the omo category and rigor explicitly at the top of each worker's `prompt`:

- `quick` / `unspecified-low` / `writing` / `git` -> State `RIGOR: LIGHT (focused mechanical execution)`.
- `unspecified-high` / `visual-engineering` / `deep-low` -> State `RIGOR: STANDARD (cross-file verification and edge-case checks)`.
- `deep-high` / `ultrabrain` -> State `RIGOR: HEAVY (deep invariant analysis, trade-off reasoning, adversarial self-check)`.
- `gate-reviewer` / `final-review` -> Spawn a fresh independent session worker with role `adversarial verifier` that never implemented the task.

## Worker Reliability

- **Self-contained assignment**: Every worker `prompt` must include `TASK`, `ROLE / RIGOR`, `WORKTREE PATH`, `DELIVERABLE`, `SCOPE`, `VERIFY`, and `STOP WHEN`, plus `@gemination` (via `mentions: ["gemination"]`) so the worker uses Gemination Pro for local file/shell operations.
- **No blind polling loops**: Wait for a wave of BlackGemini workers using `blackgemini_worker_wait` or a single background waiter script via `start_process` + `wait_process` (never `sleep` in a shell loop), then clean up with `stop_process`. If fallback `invoke_subagent` was used, end the turn and let completion wakeups resume orchestration.
- **Failure recovery**: If a worker finishes without its deliverable or reports `BLOCKED:`, record an inconclusive result in the ledger (never a pass) and respawn a narrower worker for the missing piece. Always stop/clean up timed-out or orphaned workers via `POST /api/workers/<id>/stop`.

## Usage

```text
ulw-execute [plan-name] [--worktree <absolute-path>] [--make-pr] [--ship]
```

- `plan-name` (optional): a full or partial file stem under `.omo/plans/`.
- `--worktree` (optional): reuse an existing task-owned worktree for the first phase instead of creating one; every phase runs in a task-owned worktree regardless.
- `--make-pr` (optional): deliver each phase's worktree as a pull request (push branch, open PR, hand off URL, merge only if requested).
- `--ship` (optional): full delivery lifecycle (implies `--make-pr`); stay on the job until CI/review gates pass and the PR is merged, then remove the worktree and sync `.omo/` state back.

## Goal and Todo Discipline (MANDATORY)

Do ALL of this immediately after the plan is selected, BEFORE the first implementation dispatch:

1. **Record the objective in detail**: Write the plan name, path, concrete end state, phase/task counts, delivery mode, and verification method as the first entry in `.omo/ulw-execute/ledger.jsonl` and at the top of `artifacts/planner/task.md`.
2. **Mirror every phase and checkbox**: Copy every plan wave and every column-zero checkbox (including the Final Verification Wave) into `artifacts/planner/task.md` up front.
3. **Keep state synchronized**: Mark items `[/]` when dispatched and `[x]` immediately after independent verification passes. Never batch-complete at the end. Any discovered work inside the change's blast radius is appended to `.omo/plans/<slug>.md` as a checkbox and mirrored before dispatch. A worker that finds an out-of-scope defect reports it rather than fixing it.

## Phase 1: Select the Plan

1. Check local workspace root via Gemination Pro and read `.omo/boulder.json` if it exists.
2. List work plan files under `.omo/plans/`.
3. If `plan-name` was provided, select the matching plan.
4. If one active or paused Boulder work exists for this project, resume it.
5. If no active work exists and one plan exists, select it.
6. If no selectable plan exists, enter **No-plan bootstrap** (ask the user to confirm creating a decision-complete `.omo/plans/<slug>.md` first, or invoke `ulw-plan` if available).
7. If multiple plans remain possible, ask one focused selection question.

## Phase 2: Create or Update Boulder State and Worktree

Write `.omo/boulder.json` before implementation starts. Prefix session IDs with `gemini:` so the harness can identify Gemini Task sessions:

```json
{
  "schema_version": 2,
  "active_work_id": "<work-id>",
  "works": {
    "<work-id>": {
      "work_id": "<work-id>",
      "active_plan": ".omo/plans/<plan-name>.md",
      "plan_name": "<plan-name>",
      "session_ids": ["gemini:<session_id>"],
      "status": "active",
      "worktree_path": null
    }
  }
}
```

Also record `active_work_id` and `active_plan` in Gemination Pro `work_context` so progress survives account or thread handoffs.

Every phase (plan wave) runs in its own task-owned worktree:

1. **Git `origin/main` preflight**: Run `git fetch origin`, check `git status --short` on the main repo, and verify `HEAD` vs `origin/main`. Never modify a dirty `main` checkout; branch from the clean verified integration base.
2. Record the wave's goal (checkboxes + acceptance criteria) in `.omo/ulw-execute/ledger.jsonl`.
3. Create the worktree with `git worktree add <repo>-wt/<plan>-<wave> -b <branch> <integration-base>` (or verify `--worktree` via `git worktree list --porcelain`).
4. Store the absolute path as `worktree_path` in `.omo/boulder.json`.
5. All worker edits, commands, tests, and evidence capture happen inside that worktree. Land the wave back onto the integration base once verified, then branch the next wave from the landed base.

## Parallel Delivery Lanes

- **Independent lanes -> parallel BlackGemini main-session workers**: Separate files, no shared contract; spawn concurrently via `POST /api/workers/spawn` with tiered `timeoutMs` (BlackGemini handles multi-account routing and submit staggering).
- **Dependency-ordered lanes -> wave serialization**: Group independent prerequisites into Wave N, wait for completion and verification, then dispatch Wave N+1.
- **Overlapping lanes -> isolated worktrees**: Give each lane its own worktree and branch; only the parent orchestrator merges and resolves conflicts.
- **Landing rules**: Merge each verified unit as soon as its gates pass; only the parent orchestrator merges and resolves conflicts.

## Phase 3: Execute the Next Wave

1. Read the full selected plan under `.omo/plans/`.
2. Collect all unchecked column-0 checkboxes (`- [ ] N. <title>` or `- [ ] F<n>. <title>`) in the current wave whose dependencies are satisfied. Ignore nested checkboxes under acceptance criteria or evidence sections.
3. Classify each checkbox tier (`LIGHT` default; `HEAVY` for new modules/abstractions, auth/security/session, external integrations, DB schemas/migrations, concurrency/transactions, cross-domain refactors, or explicit high-rigor requests) and record it in the ledger. Ratchet up only; never downgrade.
4. Decompose each checkbox into atomic sub-tasks sized for one worker in one run. Splittable work splits into parallel `quick` workers; cohesive hard problems stay whole under `deep-high` or `ultrabrain`.
5. Dispatch ALL independent sub-tasks via BlackGemini independent main-session workers.

Each worker `prompt` must include:

1. Goal, `ROLE / RIGOR`, and exact files or directories inside `<worktree_path>`.
2. Instruction to read existing tests covering the touched behavior first and capture a bug reproduction before any fix.
3. Implementation constraints from the plan and repository rules (including repo-specific Rust/build-host checks and ban on `/tmp/...` screenshots or anonymous file hosts).
4. Automated verification commands to run (tests, typecheck, lint, build — using `start_process` + `wait_process` + `stop_process` for >30s runs).
5. One concrete Manual-QA channel with exact tool, command/input, and binary PASS/FAIL observable (for example: live `curl -i`, real PTY/CLI stdout, DB state diff, browser/GUI screenshot under `.omo/evidence/...`). `--dry-run` and "looks right" never count.
6. Applicable adversarial classes from the 9 ultraqa classes:
   - new input parsing -> `malformed_input`
   - untrusted external text -> `prompt_injection`
   - resumable/long-running flows -> `cancel_resume`
   - generated/cached artifacts -> `stale_state`
   - uncommitted files in scope -> `dirty_worktree`
   - long external commands -> `hung_commands`
   - new/timing-sensitive tests -> `flaky_tests`
   - log-based success claims -> `misleading_success_output`
   - mid-operation interrupts -> `repeated_interruptions`
7. Required artifact path under `.omo/evidence/...` and cleanup receipt (no stray processes, temp files, ports, or browser sessions).
8. Request to return a structured `DoneClaim` JSON block.

## Phase 4: Independent Verification and Evidence Ledger

A worker `DoneClaim` is never final. Before marking any checkbox done, spawn a fresh, independent verifier worker (`AdversarialVerify`) via BlackGemini main-session spawn that did not implement the task to check all five gates:

1. **Plan reread**: confirm the checkbox and acceptance criteria.
2. **Automated verification**: re-run tests, typecheck, lint, or build in the worktree.
3. **Manual-QA channel**: confirm a real captured artifact exists under `.omo/evidence/...` and matches the observable.
4. **Adversarial QA**: probe every applicable ultraqa class (always including `stale_state`, `dirty_worktree`, and `misleading_success_output`) and verify non-applicable classes have a one-line reason.
5. **Cleanup receipt**: confirm all QA processes (`list_processes`), temp dirs, ports, and sessions were torn down.

Structured contract:

```json
{
  "DoneClaim": {
    "task": "<task id/title>",
    "changed_files": ["path"],
    "tests": ["exact command + result"],
    "manual_qa": ["artifact path"],
    "cleanup": ["receipt"],
    "risks": ["known risk or none"]
  },
  "AdversarialVerify": {
    "verdict": "confirmed | false-positive | needs-fix | needs-human-review",
    "evidence": ["file path, command, log, or artifact"],
    "repro": "exact command or manual steps",
    "confidence": 0.0
  }
}
```

- Only `confirmed` allows checkbox completion.
- On `false-positive`, `needs-fix`, or `needs-human-review`, append feedback to `.omo/ulw-execute/ledger.jsonl`, keep the checkbox unchecked, and respawn the executor worker with the exact failure.
- Append one JSON line per event to `.omo/ulw-execute/ledger.jsonl` with `event`, `plan`, `task`, `session_id` (include `worker_id` + `conversationId`), `commands`, `artifact`, `adversarial_classes`, and `cleanup`.

## Phase 5: Mark Progress and Continue

Only after `AdversarialVerify.verdict == "confirmed"`:

1. Edit `.omo/plans/<slug>.md` to flip `- [ ]` to `- [x]`.
2. Update `artifacts/planner/task.md` to `[x]`.
3. Append a `task-completed` entry to `.omo/ulw-execute/ledger.jsonl`.
4. Immediately dispatch the next ready wave without asking whether to continue.

## Completion

When all top-level checkboxes in `## TODOs` and `## Final Verification Wave` are checked:

1. Run the plan's final verification wave via a fresh verifier worker.
2. Land the worktree (direct merge, or PR lifecycle under `--make-pr` / `--ship`), sync `.omo/` state back to the main repo, and remove the worktree only after merge or explicit handoff.
3. Mark the Boulder work status as `completed` in `.omo/boulder.json` and update Gemination Pro `work_context`.
4. Output an `ORCHESTRATION COMPLETE` block listing the plan path, verification commands, artifacts, and cleanup receipts.

## Gotchas

- Never edit product code or run implementation QA in the parent orchestrator turn; always delegate to a spawned BlackGemini main-session worker.
- Never fall back to native `invoke_subagent` while BlackGemini's local API/MCP is healthy — native subagents burn per-account subagent quota.
- Keep local API credentials out of stdout, logs, and chat.
- Never save QA screenshots under `/tmp/...` or upload artifacts to anonymous file hosts (`0x0.st`, `catbox.moe`, etc.).
- Never mark a checkbox complete on tests alone or without an independent `AdversarialVerify` `confirmed` verdict.
