---
name: ultrawork
description: "The binding ultrawork-mode directive ported from mhc/omo to Gemini Task and Gemination Pro. Use when the user asks for ultrawork, ulw mode, maximum precision, outcome-first evidence-driven engineering, or rigorous end-to-end verification."
---

# ultrawork

**MANDATORY**: The first user-visible line of the turn that activates this skill MUST be exactly:

`ULTRAWORK MODE ENABLED!`

[CODE RED] Maximum precision. Outcome-first. Evidence-driven.

Deliver EXACTLY what the user asked, end-to-end working, proven by captured real-surface evidence with repository tests still green. Tests alone never prove done; a green suite proves unit contracts, not that user-facing behavior works.

## Gemini Task + BlackGemini + Gemination Pro Mapping

- **Local code, git, tests, and QA**: Use Gemination Pro file, search, git, shell, and background process tools.
- **Parallel delegation (Independent Main Sessions First)**: Prefer **BlackGemini independent main-session workers** (`blackgemini_worker_spawn` / `POST <baseUrl>/api/workers/spawn` with `chatMode: "태스크"` and `mentions: ["gemination"]` using `~/Library/Application Support/ai.dopamine.blackgemini/local-api.json`, never printing the token) for disjoint write scopes or independent read-only research so work distributes across accounts without hitting per-account native subagent limits. Fall back to native `invoke_subagent` ONLY when BlackGemini's local API/MCP is unreachable.
- **Waiting discipline**: Never `sleep` or poll in a loop. Wait on BlackGemini workers via `blackgemini_worker_wait` or a background waiter with `start_process` + `wait_process` (and if fallback `invoke_subagent` was used, end the turn and let automatic wakeup resume orchestration).
- **Checklist and durable notepad**: Maintain a durable append-only notepad in the local project (or `/tmp/ulw-<timestamp>.md` via Gemination Pro) AND mirror atomic steps into `artifacts/planner/task.md`.
- **Subsumed bootstrap**: When `ulw-execute` accompanies this directive, Boulder state + `.omo/ulw-execute/ledger.jsonl` + the `.omo/plans/` file supersede the notepad and checklist bootstrap below.

## Tier Triage (Classify Once at Bootstrap; Ratchet Up Only)

Default is **LIGHT**. Take **HEAVY** when the change set hits any concrete fact: a new module/layer/abstraction, auth/security/session/permissions, building or changing an external integration (API, queue, payment, webhook), DB schema/migration, concurrency/transactions/cache invalidation, cross-domain refactor, or the user signaled high rigor ("carefully", "thoroughly", "design first"). Never downgrade mid-task.

- **LIGHT**: Plan in the notepad; 1-2 success criteria (happy path + riskiest edge); one real-surface proof; self-review recorded in the notepad.
- **HEAVY**: 3+ success criteria (happy, edge, regression, adversarial risk), each with its own real-surface scenario and evidence; independent reviewer loop when a `ulw-plan` plan file covers the work, otherwise self-review in the notepad.

## Bootstrap (Do Before Any Edits)

1. **Survey skills and gather context**: Check available skills (`debugging`, `frontend`, `ulw-plan`, `ulw-execute`) and name the ones you will use. Run a parallel discovery wave across code, recent git history of touched paths, and existing tests. Record the ideal end state and decision points.
2. **State binding goal and success criteria**: Define upfront:
   - The user-visible deliverable and tier with one-line justification.
   - Tier-sized success criteria, each naming the exact channel, literal command/input, binary PASS/FAIL observable, and evidence artifact path.
   - `WHEN TO STOP`: the exact observable state that ends the run.
3. **Open the durable append-only notepad**: Record `Plan`, `Success criteria + QA scenarios`, `Now`, `Todo`, `Findings (path:lines)`, and `Learnings`. After any context compaction, re-read the whole notepad first and resume from `Now`.
4. **Mirror granular todos**: Track each atomic step (`path: action for criterion - verify by check`) in `artifacts/planner/task.md` and flip states immediately on transition.

## Manual-QA Channels

Run real-surface proof through the channel that faithfully exercises the surface:

1. **HTTP**: Live endpoint with `curl -i` capturing status, headers, and body.
2. **CLI / Data**: Live CLI stdout, DB state diff, or parsed config dump.
3. **Browser / Web UI**: Real rendered page verification (desktop and mobile widths) with screenshots and action logs.
4. **Desktop / GUI**: Live app verification via OS-level automation and screenshots.

`--dry-run`, printing commands, "should work", and "looks correct" never count as evidence.

## Execution Loop (READ -> CHANGE -> RUN -> CLEAN)

Until every success criterion passes with captured evidence:

1. **READ**: Read existing tests covering the touched behavior first. Reproduce a bug before fixing it; verify existing tests pass on unchanged code before refactoring. A test that contradicts intent before your change is a finding, never edited green silently.
2. **CHANGE**: Make the smallest correct production change per unit. Add tests only where the repository keeps tests for that behavior and a regression would otherwise escape QA. Never write tests that mirror implementation details or suppress lints/errors/test failures.
3. **RUN**: Execute the named real-surface QA scenario plus affected tests. Record PASS/FAIL and the artifact path in the notepad.
4. **CLEAN (PAIRED, NEVER SKIP)**: Tear down every QA resource spawned (background PIDs, bound ports, temp files/dirs, browser sessions, worker sessions, containers) and record a one-line cleanup receipt in the notepad. Leftover QA state means NOT done.
5. **COMMIT ATOMICALLY**: Match observed `git log` conventions (`git log --oneline -20` and `git log -5 -- <touched paths>`). Commit each verified unit atomically rather than one end-of-run omnibus commit (unless commits are forbidden this session).

## Verification Gate

- **Bare `ultrawork` run (no `.omo/plans/` file)**: Record a thorough self-review in the notepad (re-read diff, run diagnostics/tests, confirm every criterion's evidence and cleanup receipt).
- **Planned HEAVY run (backed by a `ulw-plan` file)**: Spawn a fresh independent verifier worker (BlackGemini main-session worker; fallback `invoke_subagent`) with the goal, criteria, evidence, and diff. Fix every criterion-cited blocker and re-verify up to 2 times; ask the user via `ask_question` if blockers remain.

## Output Discipline and Stop Rules

- First line literally: `ULTRAWORK MODE ENABLED!`
- After bootstrap: 1-2 paragraph plan summary + notepad path.
- Final message: outcome, success-criteria checklist with evidence references, notepad path, reviewer verdict (if triggered), and commit list (`<sha> <subject>`).
- **Stop immediately** once every criterion passes with captured evidence, every cleanup receipt is recorded, and the user's real problem is solved in observable behavior. After 2 identical failed attempts at one step, surface what was tried and ask the user before retrying.
