# Shared Worker Spawning Policy (Canonical)

This document is the single canonical policy for spawning, waiting on, and cleaning up parallel workers across all five Ultrawork skills (`ultrawork`, `ulw-plan`, `ulw-execute`, `ulw-loop`, `ulw-research`) in `/Users/indo/code/project/gemini-omo-skills/`.

## 1. Mandatory Default: Independent Main Sessions First

Always spawn **BlackGemini independent main-session workers** instead of Gemini's native `invoke_subagent`. Native subagents share the parent account's per-account subagent quota and are capped at depth-1, whereas BlackGemini spawns independent main sessions across accounts with automatic least-loaded routing, per-account concurrency caps, and submit staggering.

### Primary Channel A — BlackGemini MCP (when connected)

Use the connected BlackGemini MCP tools directly:
- `blackgemini_worker_spawn` (default `chat_mode: "태스크"`, `mentions: ["gemination"]`, tiered `timeoutMs`)
- `blackgemini_worker_wait`
- `blackgemini_worker_status`
- `blackgemini_worker_list`
- `blackgemini_worker_stop`

### Primary Channel B — BlackGemini Local REST API (via Gemination Pro)

When BlackGemini MCP is not attached to the current session, read `baseUrl` and `token` from `~/Library/Application Support/ai.dopamine.blackgemini/local-api.json` inside a shell/Node/Python invocation (**never print, echo, or log the bearer token value**) and call:
- `GET <baseUrl>/health` — liveness check before assuming fallback
- `POST <baseUrl>/api/workers/spawn` (`Authorization: Bearer <token>`) with JSON body:
  ```json
  {
    "prompt": "@gemination ...",
    "chatMode": "태스크",
    "mentions": ["gemination"],
    "timeoutMs": 600000
  }
  ```
- `POST <baseUrl>/api/workers/<worker_id>/wait` — block until worker finishes or times out
- `GET <baseUrl>/api/workers` / `GET <baseUrl>/api/workers/<worker_id>` — inspect active/completed workers
- `POST <baseUrl>/api/workers/<worker_id>/stop` — stop a timed-out, stuck, or superseded worker

### Fallback ONLY — Native `invoke_subagent`

Use native `invoke_subagent` **ONLY** when:
1. BlackGemini's local API/MCP is unreachable (`GET <baseUrl>/health` fails), **or**
2. The user explicitly asks for native subagents.

When fallback `invoke_subagent` is used, end the turn and wait for completion wakeups rather than polling.

## 2. Tiered `timeoutMs` Budget

Choose `timeoutMs` by workload class instead of hardcoding a single flat timeout:

| Workload Tier | `timeoutMs` | Duration | Typical Tasks |
| --- | --- | --- | --- |
| **Explore / Quick / Read-Only** | `300000` | 5 min | Codebase exploration, research workers, documentation audits, quick single-file checks, read-only verifiers |
| **Implement / Test / Build** | `600000` – `900000` | 10 – 15 min | Feature/bugfix implementation with tests, multi-file refactors, Rust/Cargo/Tauri or TypeScript/Bun builds, full QA suites |

- Use `600000` (10 min) as the default for standard implementation + test todos.
- Use `900000` (15 min) for heavy Rust/Cargo compilation, cross-layer migrations, or full-suite verification waves.

## 3. Waiting & `stop_process` Cleanup Rules

1. **No blind polling loops**: Never run `sleep` loops inside synchronous `run_command` calls (which are capped at 120s).
2. **Wave waiting via `start_process` + `wait_process`**: When awaiting a parallel wave of REST workers (or any build/test/SSH command expected to exceed 30s), launch a single waiter script via Gemination `start_process` and block with `wait_process`.
3. **Mandatory `stop_process` cleanup**:
   - Whenever a background waiter, dev server, or long-running build/test process finishes, times out, or is aborted, explicitly terminate it with Gemination `stop_process` if it is still running.
   - Before reporting completion, check `list_processes` and confirm no orphaned waiter or QA background processes remain.
4. **Worker lifecycle cleanup**:
   - Always terminate timed-out, hung, or superseded BlackGemini workers via `blackgemini_worker_stop` or `POST <baseUrl>/api/workers/<worker_id>/stop`.
   - Never leave dangling workers consuming account concurrency slots.

## 4. Self-Contained Worker Assignment Contract

Every spawned worker `prompt` must be self-contained (workers do not inherit parent chat history) and include:
- `@gemination` (and `"mentions": ["gemination"]` in the spawn payload) when local file, git, or shell access is needed
- `TASK`: exact objective and plan/todo reference
- `ROLE / RIGOR`: mapped tier (`LIGHT`, `STANDARD`, `HEAVY`, or `adversarial verifier`)
- `WORKTREE PATH`: exact isolated worktree or repo directory to operate in
- `DELIVERABLE`: concrete files, commits, or outputs expected
- `SCOPE`: explicit in-scope and must-not-touch boundaries
- `VERIFY`: exact automated commands and manual-QA observables to execute
- `STOP WHEN`: binary completion condition and required output format (e.g., `DoneClaim` JSON block)

### Category-to-Rigor Mapping

- `quick` / `unspecified-low` / `writing` / `git` -> `RIGOR: LIGHT (focused mechanical execution)`
- `unspecified-high` / `visual-engineering` / `deep-low` -> `RIGOR: STANDARD (cross-file verification and edge-case checks)`
- `deep-high` / `ultrabrain` -> `RIGOR: HEAVY (deep invariant analysis, trade-off reasoning, adversarial self-check)`
- `gate-reviewer` / `final-review` -> fresh independent session worker with role `adversarial verifier` that never implemented the task

## 5. Failure Recovery & Security Invariants

- **Inconclusive results are never passes**: If a worker exits without its deliverable, hits timeout, or reports `BLOCKED:`, record an inconclusive status in the ledger, stop the worker if still active, and respawn a narrower worker for the missing piece.
- **Zero secret leakage**: Never print `local-api.json` tokens or credentials to stdout, logs, evidence files, or chat replies.
- **Worktree isolation**: Parallel workers touching overlapping files must use separate git worktrees; only the parent orchestrator merges branches and resolves conflicts.
