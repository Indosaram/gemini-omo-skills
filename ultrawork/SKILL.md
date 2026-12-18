---
name: ultrawork
description: Outcome-first, evidence-driven engineering workflow ported from mhc/omo to Gemini Task, Gemination Pro, and BlackGemini independent main-session workers. Use when the user asks for ultrawork, ulw mode, maximum precision, or rigorous end-to-end verification.
---

# ultrawork

The first user-visible line of the turn that activates this skill MUST be:

`ULTRAWORK MODE ENABLED!`

Deliver what the user asked for end-to-end, backed by captured real-surface evidence with repository tests passing. Unit tests alone verify contracts, not full user-facing behavior.

## Worker Spawning Policy (MANDATORY: Independent Main Sessions First)

Always spawn **BlackGemini independent main-session workers** instead of Gemini's native `invoke_subagent`, because native subagents share the parent account's per-account subagent quota and are capped at depth-1.

1. **Primary - BlackGemini MCP (if connected)**: Use `blackgemini_worker_spawn`, `blackgemini_worker_wait`, `blackgemini_worker_status`, `blackgemini_worker_list`, and `blackgemini_worker_stop`.
2. **Primary - BlackGemini Local REST API (via Gemination Pro `run_command` / `start_process`)**: When BlackGemini MCP is not directly attached to the current session, read `baseUrl` and `token` from `~/Library/Application Support/ai.dopamine.blackgemini/local-api.json` (never print the token value) and call:
   - `POST <baseUrl>/api/workers/spawn` (`Authorization: Bearer <token>`) with `{"prompt": "...", "mentions": ["gemination"], "timeoutMs": 300000}`
   - `POST <baseUrl>/api/workers/<worker_id>/wait` (or wait for a parallel wave in a single background script via `start_process` + `wait_process`)
   - `GET <baseUrl>/api/workers` / `GET <baseUrl>/api/workers/<worker_id>`
   - `POST <baseUrl>/api/workers/<worker_id>/stop`
   BlackGemini automatically applies least-loaded multi-account routing, per-account concurrency caps, and submit staggering.
3. **Fallback ONLY**: Use native `invoke_subagent` ONLY if BlackGemini's local API/MCP is unreachable (`GET <baseUrl>/health` fails) or the user explicitly asks for native subagents.

## BlackGemini + Gemination Pro Mapping

- **Local code, git, tests, and QA**: Use Gemination Pro file, search, git, shell, and background process tools.
- **Parallel delegation**: Spawn BlackGemini independent main-session workers in one parallel burst for disjoint write scopes or independent read-only research (pass full paths, worktree/cwd, criteria, and `mentions: ["gemination"]` up front; fall back to `invoke_subagent` only if BlackGemini API/MCP is unreachable).
- **Waiting discipline**: Never `sleep` or poll in a loop. Wait for BlackGemini worker waves via `blackgemini_worker_wait` or a single background waiter script (`start_process` + `wait_process`); if fallback `invoke_subagent` is used, end the turn and let automatic wakeup resume orchestration. Clean up timed-out or orphaned workers via `POST /api/workers/<id>/stop`.
- **Checklist and durable notepad**: Maintain an append-only notepad in the local project (`.omo/ulw-notepad-<timestamp>.md` via Gemination Pro) and mirror atomic steps into `artifacts/planner/task.md`.
- **Subsumed bootstrap**: When `ulw-execute` accompanies this skill, Boulder state + `.omo/ulw-execute/ledger.jsonl` + the `.omo/plans/` file supersede the notepad and checklist bootstrap below.

## Tier Triage (Classify Once at Bootstrap; Ratchet Up Only)

Default is **LIGHT**. Choose **HEAVY** when the change introduces a new module or abstraction, touches access control or session state, modifies an external integration, alters DB schemas or migrations, involves concurrency or cache invalidation, spans multiple domains, or when the user asks for high rigor. Never downgrade mid-task.

- **LIGHT**: Plan in the notepad; 1-2 success criteria (happy path + riskiest edge); one real-surface proof; self-review recorded in the notepad.
- **HEAVY**: 3+ success criteria (happy, edge, regression, adversarial risk), each with its own real-surface scenario and evidence; independent verifier worker when a `ulw-plan` plan file covers the work, otherwise self-review in the notepad.

## Bootstrap (Before Any Edits)

1. **Survey skills and gather context**: Check available skills (`frontend`, `ulw-plan`, `ulw-execute`, `ulw-loop`, `ulw-research`) and run a parallel discovery wave across code, recent git history of touched paths, and existing tests.
2. **State goal and success criteria**: Define upfront:
   - The user-visible deliverable and tier with a one-line rationale.
   - Tier-sized success criteria, each naming the QA channel, exact input/command, binary PASS/FAIL observable, and evidence artifact path.
   - `WHEN TO STOP`: the exact observable state that ends the run.
3. **Open the durable notepad**: Record `Plan`, `Success criteria + QA scenarios`, `Now`, `Todo`, `Findings (path:lines)`, and `Learnings`. After any context compaction, re-read the notepad first and resume from `Now`.
4. **Mirror granular todos**: Track each atomic step in `artifacts/planner/task.md` and flip states immediately on transition.

## Manual-QA Channels

Exercise the actual user-facing surface:

1. **HTTP**: Live endpoint check verifying status and response output.
2. **CLI / Data**: Live CLI stdout, DB state diff, or parsed config output.
3. **Browser / Web UI**: Rendered page verification (desktop and mobile widths) with screenshots and action logs.
4. **Desktop / GUI**: Live app verification with screenshots.

Dry runs and assumptions never count as evidence.

## Execution Loop (READ -> CHANGE -> RUN -> CLEAN)

1. **READ**: Read existing tests covering the touched behavior first. Reproduce a bug before fixing it; verify existing tests pass before refactoring.
2. **CHANGE**: Make the smallest correct production change per unit. Add tests where the repo keeps tests for that behavior; never suppress lints, errors, or failing tests.
3. **RUN**: Execute the named real-surface QA scenario plus affected tests. Record PASS/FAIL and the artifact path in the notepad.
4. **CLEAN (PAIRED, NEVER SKIP)**: Tear down every spawned QA resource (processes, temp files, ports, browser sessions) and record a one-line cleanup receipt in the notepad.
5. **COMMIT ATOMICALLY**: Match observed repo commit conventions and commit each verified unit atomically (unless commits are disabled for the session).

## Verification Gate

- **Bare `ultrawork` run (no `.omo/plans/` file)**: Record a thorough self-review in the notepad (re-read diff, run diagnostics/tests, confirm every criterion's evidence and cleanup receipt).
- **Planned HEAVY run (backed by a `ulw-plan` file)**: Spawn a fresh independent verifier worker via BlackGemini main-session spawn (fallback: `invoke_subagent` only if unreachable) with the goal, criteria, evidence, and diff. Fix every criterion-cited blocker and re-verify up to 2 times; ask the user via `ask_question` if blockers remain.

## Output Discipline and Stop Rules

- First line: `ULTRAWORK MODE ENABLED!`
- After bootstrap: brief plan summary + notepad path.
- Final message: outcome, success-criteria checklist with evidence references, notepad path, reviewer verdict (if triggered), and commit list.
- Never print the `local-api.json` bearer token to stdout, logs, or chat.
- Stop immediately once every criterion passes with captured evidence and every cleanup receipt is recorded. After 2 identical failed attempts at one step, surface what was tried and ask the user before retrying.
