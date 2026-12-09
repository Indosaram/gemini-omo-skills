---
name: ulw-execute
description: "Executes a written ulw-plan work plan with Boulder state, evidence ledger, git worktree discipline, and parallel Gemini Task subagents via Gemination Pro. Use when the user says ulw-execute, start work, or asks to execute a .omo/plans work plan."
---

# ulw-execute

Execute a work plan until every top-level checkbox is complete. This skill ports the `mhc/omo` `ulw-execute` orchestrator harness to Gemini Task with Gemination Pro for local repository operations.

## ABSOLUTE RULE: YOU ARE AN ORCHESTRATOR, NEVER THE IMPLEMENTER

**YOU DO NOT WRITE PRODUCT CODE. YOU DO NOT EDIT PRODUCT FILES. YOU DO NOT RUN IMPLEMENTATION QA YOURSELF. EVERY unit of implementation, test, QA, and review work MUST be delegated to a spawned subagent. NO EXCEPTIONS.**

Your hands touch only plan selection, `.omo/` state (Boulder, ledger, plan checkboxes), workspace checklist (`artifacts/planner/task.md`), decomposition, subagent dispatch, verdicts, git worktree setup/merging, and evidence records. About to edit a product file or run an implementation command yourself? **STOP. SPAWN A SUBAGENT INSTEAD.** Orchestrate at **MAXIMUM PARALLELISM**: every independent unit runs concurrently; only named dependencies serialize.

## Gemini Task Harness Tool Compatibility

Translate any OpenCode, Senpi, or Codex tool reference into its Gemini Task + Gemination Pro equivalent:

| omo / OpenCode / Codex reference | Gemini Task + Gemination Pro equivalent |
| --- | --- |
| `task(...)` / `multi_agent_v1.spawn_agent` | `invoke_subagent` (emit multiple calls in one turn for parallel fan-out; depth-1 only, children cannot spawn subagents) |
| `task_send(...)` / `send_input` | `send_message` with the target subagent's `conversation_id` |
| `background_output` / `wait_agent` / `task_output` | End turn after spawning; on wakeup call `conversations:list` (`only_return_subagents: true`) and `conversations:read` (never poll or sleep) |
| `team_*(...)` | Parallel `invoke_subagent` workers in separate git worktrees; parent relays cross-lane discoveries via `send_message` |
| `create_goal` / `todo` | Mirror into `artifacts/planner/task.md` AND `.omo/plans/<slug>.md` column-0 checkboxes |
| Local files, `.omo/`, `git worktree`, tests, QA | Gemination Pro local file, search, git, shell, and background process tools |
| `ulw-execute-continuation` hook | Keep the next wave dispatched before ending a turn so subagent completion wakeups drive continuation |

When translating `load_skills=[...]`, explicitly name the required skills (such as `debugging`, `frontend`, or `ulw-plan`) inside the subagent's `description`.

### Category and tier mapping for Gemini Task

Gemini Task subagents do not take a `category` or model-tier parameter. Pass the omo category and rigor explicitly at the top of each subagent's `description`:

- `quick` / `unspecified-low` / `writing` / `git` -> State `RIGOR: LIGHT (focused mechanical execution)`.
- `unspecified-high` / `visual-engineering` / `deep-low` -> State `RIGOR: STANDARD (cross-file verification and edge-case checks)`.
- `deep-high` / `ultrabrain` -> State `RIGOR: HEAVY (deep invariant analysis, trade-off reasoning, adversarial self-check)`.
- `gate-reviewer` / `final-review` -> Spawn a fresh subagent with role `adversarial verifier` that never implemented the task.

## Gemini Task Subagent Reliability

- **Depth-1 constraint**: Subagents in Gemini Task cannot spawn nested subagents. Before dispatching implementation workers, the parent orchestrator must gather any shared repo context (using parallel read-only explorer subagents if needed) and paste all needed paths, symbols, constraints, and worktree paths directly into each worker's `description`.
- **Self-contained assignment**: Every `invoke_subagent` description must include `TASK`, `ROLE / RIGOR`, `WORKTREE PATH`, `DELIVERABLE`, `SCOPE`, `VERIFY`, and `STOP WHEN`, plus an instruction to use Gemination Pro for local file/shell operations.
- **No polling**: After spawning a parallel wave, end the turn (or do independent parent-only `.omo/` bookkeeping) and wait for automatic wakeup. When woken, check all subagents with `conversations:list` (`only_return_subagents: true`). If some subagents are still active, wait without reporting partial progress.
- **Failure recovery**: If a subagent finishes without its deliverable or reports `BLOCKED:`, record an inconclusive result in the ledger (never a pass) and respawn a narrower subagent for the missing piece.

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

1. Record the wave's goal (checkboxes + acceptance criteria) in `.omo/ulw-execute/ledger.jsonl`.
2. Create the worktree with `git worktree add <repo>-wt/<plan>-<wave> -b <branch> <integration-base>` (or verify `--worktree` via `git worktree list --porcelain`).
3. Store the absolute path as `worktree_path` in `.omo/boulder.json`.
4. All worker edits, commands, tests, and evidence capture happen inside that worktree. Land the wave back onto the integration base once verified, then branch the next wave from the landed base.

## Parallel Delivery Lanes

- **Independent lanes -> parallel subagents**: Separate files, no shared contract; emit one parallel `invoke_subagent` burst in a single turn.
- **Dependency-ordered lanes -> wave serialization**: Group independent prerequisites into Wave N, wait for automatic wakeup and verification, then dispatch Wave N+1.
- **Overlapping lanes -> isolated worktrees + parent relay**: Give each lane its own worktree and branch; parent relays mid-flight contract discoveries via `send_message`.
- **Landing rules**: Merge each verified unit as soon as its gates pass; only the parent orchestrator merges and resolves conflicts.

## Phase 3: Execute the Next Wave

1. Read the full selected plan under `.omo/plans/`.
2. Collect all unchecked column-0 checkboxes (`- [ ] N. <title>` or `- [ ] F<n>. <title>`) in the current wave whose dependencies are satisfied. Ignore nested checkboxes under acceptance criteria or evidence sections.
3. Classify each checkbox tier (`LIGHT` default; `HEAVY` for new modules/abstractions, auth/security/session, external integrations, DB schemas/migrations, concurrency/transactions, cross-domain refactors, or explicit high-rigor requests) and record it in the ledger. Ratchet up only; never downgrade.
4. Decompose each checkbox into atomic sub-tasks sized for one subagent in one run. Splittable work splits into parallel `quick` workers; cohesive hard problems stay whole under `deep-high` or `ultrabrain`.
5. Dispatch ALL independent sub-tasks in one parallel `invoke_subagent` burst.

Each subagent `description` must include:

1. Goal, `ROLE / RIGOR`, and exact files or directories inside `<worktree_path>`.
2. Instruction to read existing tests covering the touched behavior first and capture a bug reproduction before any fix.
3. Implementation constraints from the plan and repository rules.
4. Automated verification commands to run (tests, typecheck, lint, build).
5. One concrete Manual-QA channel with exact tool, command/input, and binary PASS/FAIL observable (for example: live `curl -i`, real PTY/CLI stdout, DB state diff, browser/GUI screenshot). `--dry-run` and "looks right" never count.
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
7. Required artifact path and cleanup receipt (no stray processes, temp files, ports, or browser sessions).
8. Request to return a structured `DoneClaim` JSON block.

## Phase 4: Independent Verification and Evidence Ledger

A worker `DoneClaim` is never final. Before marking any checkbox done, spawn a fresh, independent verifier subagent (`AdversarialVerify`) that did not implement the task to check all five gates:

1. **Plan reread**: confirm the checkbox and acceptance criteria.
2. **Automated verification**: re-run tests, typecheck, lint, or build in the worktree.
3. **Manual-QA channel**: confirm a real captured artifact exists and matches the observable.
4. **Adversarial QA**: probe every applicable ultraqa class (always including `stale_state`, `dirty_worktree`, and `misleading_success_output`) and verify non-applicable classes have a one-line reason.
5. **Cleanup receipt**: confirm all QA processes, temp dirs, ports, and sessions were torn down.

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
- On `false-positive`, `needs-fix`, or `needs-human-review`, append feedback to `.omo/ulw-execute/ledger.jsonl`, keep the checkbox unchecked, and respawn the executor subagent with the exact failure.
- Append one JSON line per event to `.omo/ulw-execute/ledger.jsonl` with `event`, `plan`, `task`, `session_id`, `commands`, `artifact`, `adversarial_classes`, and `cleanup`.

## Phase 5: Mark Progress and Continue

Only after `AdversarialVerify.verdict == "confirmed"`:

1. Edit `.omo/plans/<slug>.md` to flip `- [ ]` to `- [x]`.
2. Update `artifacts/planner/task.md` to `[x]`.
3. Append a `task-completed` entry to `.omo/ulw-execute/ledger.jsonl`.
4. Immediately dispatch the next ready wave without asking whether to continue.

## Completion

When all top-level checkboxes in `## TODOs` and `## Final Verification Wave` are checked:

1. Run the plan's final verification wave via a fresh verifier subagent.
2. Land the worktree (direct merge, or PR lifecycle under `--make-pr` / `--ship`), sync `.omo/` state back to the main repo, and remove the worktree only after merge or explicit handoff.
3. Mark the Boulder work status as `completed` in `.omo/boulder.json` and update Gemination Pro `work_context`.
4. Output an `ORCHESTRATION COMPLETE` block listing the plan path, verification commands, artifacts, and cleanup receipts.

## Gotchas

- Never edit product code or run implementation QA in the parent orchestrator turn; always delegate to a subagent.
- Never assume a subagent can spawn its own explorer or helper subagents; pass full file paths, worktree paths, and context up front.
- Never poll `conversations:list` in a loop or sleep while waiting for workers; end the turn and let completion wakeups resume orchestration.
- Never mark a checkbox complete on tests alone or without an independent `AdversarialVerify` `confirmed` verdict.
