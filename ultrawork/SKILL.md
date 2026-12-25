---
name: ultrawork
description: Outcome-first, evidence-driven engineering workflow ported from mhc/omo to Gemini Task, Gemination Pro, and BlackGemini independent main-session workers. Use when the user asks for ultrawork, ulw mode, maximum precision, or rigorous end-to-end verification.
---
# ultrawork

Start the activating turn with a brief status line (`Ultrawork active`) and deliver what the user asked for end-to-end, backed by captured real-surface evidence with repository tests passing. Unit tests alone verify contracts, not full user-facing behavior.

## Worker Spawning Policy (Canonical Pointer)

Follow `/Users/indo/code/project/gemini-omo-skills/shared/worker-spawning-policy.md` as the single canonical worker policy (read via Gemination Pro `read_file` when spawning). Key invariants:

- **Independent main sessions first**: Always spawn BlackGemini independent main-session workers (BlackGemini MCP `blackgemini_worker_*`, or local REST API via `~/Library/Application Support/ai.dopamine.blackgemini/local-api.json` with `chatMode: "태스크"`, `mentions: ["gemination"]`). Fall back to native `invoke_subagent` ONLY when BlackGemini API/MCP is unreachable (`GET <baseUrl>/health` fails) or explicitly requested.
- **Tiered `timeoutMs`**: `300000` (5 min) for explore, read-only, or quick verification workers; `600000`–`900000` (10–15 min) for implementation, test, and build workloads (`900000` for heavy Rust/Cargo or full-suite builds).
- **Waiting & cleanup**: Wait via `blackgemini_worker_wait` or a single `start_process` + `wait_process` waiter (never `sleep` loops), stop timed-out/orphaned workers via `blackgemini_worker_stop` / `POST /api/workers/<id>/stop`, clean up background processes with `stop_process`, and keep local API credentials out of stdout, logs, and chat.

## BlackGemini + Gemination Pro Mapping

- **Local code, git, tests, and QA**: Use Gemination Pro file, search, git, shell, and background process tools.
- **Parallel delegation**: Spawn BlackGemini independent main-session workers in one parallel burst for disjoint write scopes or independent read-only research (pass full paths, worktree/cwd, criteria, and `mentions: ["gemination"]` up front; fall back to `invoke_subagent` only if BlackGemini API/MCP is unreachable).
- **Checklist and durable notepad**: Maintain an append-only notepad in the local project (`.omo/ulw-notepad-<timestamp>.md` via Gemination Pro) and mirror atomic steps into `artifacts/planner/task.md`.
- **Subsumed bootstrap**: When `ulw-execute` accompanies this skill, Boulder state + `.omo/ulw-execute/ledger.jsonl` + the `.omo/plans/` file supersede the notepad and checklist bootstrap below.

## Operational Guardrails

- **Inventory-First & Ground-Truth Gate**: Before proposing edits, classifying scope, or declaring completion, build a verified inventory of target files, symbols, configs, and live git/runtime state directly from disk and tool output—never from memory or stale summaries. Re-verify ground truth at the current tree before marking any criterion passed.
- **Long/Polluted-Session Handoff Trigger**: If a session reaches 15+ turns, hits repeated tool/edit rejections, or shows context drift after compaction, flush current state, verified evidence paths, and exact next steps into `.omo/ulw-notepad-<timestamp>.md` (and Gemination Pro `work_context`) and hand off cleanly to a fresh session rather than continuing in a polluted context.
- **Gemination Tooling Guardrails**:
  - **No `/tmp/...` for QA screenshots or evidence**: Store all QA screenshots, captures, and logs inside the workspace under `.omo/evidence/...` so Gemination Pro `read_image` and `read_file` can inspect them directly.
  - **Long-running commands (>30s)**: Mandate `start_process` + `wait_process` for any build, test suite, SSH command, or waiter expected to exceed 30s (never synchronous `run_command` for long runs), and always terminate finished/timed-out/aborted processes with `stop_process` (confirm clean via `list_processes`).
  - **Repo-specific Rust/build-host verification**: Before running Cargo/Rust, Tauri, or native builds, inspect the repo's actual `Cargo.toml`, `package.json` scripts, `#[cfg(...)]` platform gates, and local build-host toolchain instead of assuming generic build commands.
- **No External Anonymous File Hosts**: Never upload screenshots, logs, diffs, or artifacts to external anonymous file hosts (`0x0.st`, `catbox.moe`, `transfer.sh`, `file.io`, public pastebins, etc.). Keep all evidence local under `.omo/`.

## Tier Triage (Classify Once at Bootstrap; Ratchet Up Only)

Default is **LIGHT**. Choose **HEAVY** when the change introduces a new module or abstraction, touches access control or session state, modifies an external integration, alters DB schemas or migrations, involves concurrency or cache invalidation, spans multiple domains, or when the user asks for high rigor. Do not downgrade mid-task.

- **LIGHT**: Plan in the notepad; 1-2 success criteria (happy path + riskiest edge); one real-surface proof; self-review recorded in the notepad.
- **HEAVY**: 3+ success criteria (happy, edge, regression, and failure-mode checks), each with its own real-surface scenario and evidence; independent verifier worker when a `ulw-plan` plan file covers the work, otherwise self-review in the notepad.

## Bootstrap (Before Any Edits)

1. **Inventory & gather context**: Check available skills (`frontend`, `ulw-plan`, `ulw-execute`, `ulw-loop`, `ulw-research`) and run a parallel discovery wave across code, recent git history of touched paths, and existing tests to establish ground truth.
2. **State goal and success criteria**: Define upfront:
   - The user-visible deliverable and tier with a one-line rationale.
   - Tier-sized success criteria, each naming the QA channel, exact input/command, binary PASS/FAIL observable, and evidence artifact path under `.omo/evidence/...`.
   - `WHEN TO STOP`: the exact observable state that ends the run.
3. **Open the durable notepad**: Record `Plan`, `Success criteria + QA scenarios`, `Now`, `Todo`, `Findings (path:lines)`, and `Learnings`. After any context compaction, re-read the notepad first and resume from `Now`.
4. **Mirror granular todos**: Track each atomic step in `artifacts/planner/task.md` and flip states immediately on transition.

## Manual-QA Channels

Exercise the actual user-facing surface:

1. **HTTP**: Live endpoint check verifying status and response output.
2. **CLI / Data**: Live CLI stdout, DB state diff, or parsed config output.
3. **Browser / Web UI**: Rendered page verification (desktop and mobile widths) with screenshots saved under `.omo/evidence/...` and action logs.
4. **Desktop / GUI**: Live app verification with screenshots saved under `.omo/evidence/...`.

Dry runs and assumptions do not count as evidence.

## Execution Loop (READ -> CHANGE -> RUN -> CLEAN)

1. **READ**: Read existing tests covering the touched behavior first. Reproduce a bug before fixing it; verify existing tests pass before refactoring.
2. **CHANGE**: Make the smallest correct production change per unit. Add tests where the repo keeps tests for that behavior; do not suppress lints, errors, or failing tests.
3. **RUN**: Execute the named real-surface QA scenario plus affected tests (using `start_process` + `wait_process` for >30s runs). Record PASS/FAIL and the artifact path in the notepad.
4. **CLEAN (Paired Cleanup)**: Tear down every spawned QA resource (processes via `stop_process`, temp files, ports, browser sessions, workers) and record a one-line cleanup receipt in the notepad.
5. **COMMIT ATOMICALLY**: Match observed repo commit conventions and commit each verified unit atomically (unless commits are disabled for the session).

## Verification Gate

- **Bare `ultrawork` run (no `.omo/plans/` file)**: Record a thorough self-review in the notepad (re-read diff, run diagnostics/tests, confirm every criterion's ground-truth evidence and cleanup receipt).
- **Planned HEAVY run (backed by a `ulw-plan` file)**: Spawn a fresh independent verifier worker via BlackGemini main-session spawn (fallback: `invoke_subagent` only if unreachable) with the goal, criteria, evidence, and diff. Fix every criterion-cited blocker and re-verify up to 2 times; ask the user via `ask_question` if blockers remain.

## Output Discipline and Stop Rules

- Status line on activation: `Ultrawork active`
- After bootstrap: brief plan summary + notepad path.
- Final message: outcome, success-criteria checklist with evidence references, notepad path, reviewer verdict (if triggered), and commit list.
- Keep any local API credentials out of stdout, logs, and chat.
- Stop immediately once every criterion passes with captured evidence and every cleanup receipt is recorded. After 2 identical failed attempts at one step, surface what was tried and ask the user before retrying.
