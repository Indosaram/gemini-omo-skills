---
name: ulw-research
description: "Runs maximum-saturation parallel research with BlackGemini independent main-session workers, EXPAND lead chasing, adversarial skeptic debate, code-backed claim verification, claim-graph gating, and cited synthesis via Gemination Pro. Activates ONLY on an explicit user request for ulw-research, ulw research, ultradebate/hyperdebate research, deep research, or an ultra-precise investigation in any language."
---

# ulw-research

Maximum-saturation parallel research orchestration ported from `mhc/omo` to Gemini Task, Gemination Pro, and BlackGemini independent main-session workers. Scope the topic solo, fan out parallel independent session workers over every orthogonal axis, chase every surfaced `EXPAND` lead until leads run dry, cross-critique contested claims via skeptic/red-team workers, verify contested or performance-shaped claims by executing code, and deliver a cited synthesis where every claim carries a source or proof.

## Activation

Run this skill ONLY when the user explicitly demands it: `ulw-research`, `ulw research`, `ultradebate`/`hyperdebate` research, or an explicit request for deep research or an ultra-precise investigation in any language. Do not self-activate for ordinary questions, debugging, or implementation context-gathering.

The FIRST user-visible line of the turn that activates this skill MUST be:

`ULW-RESEARCH MODE ENABLED!`

If another active mode mandates its own first line (such as `ULTRAWORK MODE ENABLED!`), print that mode's line first and `ULW-RESEARCH MODE ENABLED!` on the next line.

While active, exhaustive coverage is the assignment: this mode supersedes default single-pass or two-wave exploration limits. The convergence rules in Phase 2 are the only stop rules.

## Worker Spawning Policy (MANDATORY: Independent Main Sessions First)

Always spawn **BlackGemini independent main-session workers** instead of Gemini's native `invoke_subagent`, because saturation research needs high fan-out across accounts without exhausting per-account subagent quota.

1. **Primary - BlackGemini MCP (if connected)**: Use `blackgemini_worker_spawn`, `blackgemini_worker_wait`, `blackgemini_worker_status`, `blackgemini_worker_list`, and `blackgemini_worker_stop`.
2. **Primary - BlackGemini Local REST API (via Gemination Pro `run_command` / `start_process`)**: When BlackGemini MCP is not directly attached to the current session, read `baseUrl` and `token` from `~/Library/Application Support/ai.dopamine.blackgemini/local-api.json` (never print the token value) and call:
   - `POST <baseUrl>/api/workers/spawn` (`Authorization: Bearer <token>`) with `{"prompt": "...", "chatMode": "태스크", "mentions": ["gemination"], "timeoutMs": 300000}`
   - `POST <baseUrl>/api/workers/<worker_id>/wait` (or wait for an entire parallel wave in a single background script via `start_process` + `wait_process`)
   - `GET <baseUrl>/api/workers` / `GET <baseUrl>/api/workers/<worker_id>`
   - `POST <baseUrl>/api/workers/<worker_id>/stop`
   BlackGemini automatically applies least-loaded multi-account routing, per-account concurrency caps, and submit staggering.
3. **Fallback ONLY**: Use native `invoke_subagent` ONLY if BlackGemini's local API/MCP is unreachable (`GET <baseUrl>/health` fails) or the user explicitly asks for native subagents.

## Local-Only Short Path

Before spawning anything, write the Phase 0 triage line. If `External: no`, Scale is at most 3 axes in one local repo, and the deliverable is a chat answer or short Markdown note, skip the swarm and journal: read the relevant local files in one batched pass, settle contested behavior with one scratch run, and answer with `path:line` and run-output citations. Escalate to the full protocol if any finding requires external sources.

## Phase 0 - Scope Solo and Open the Journal

Decompose the query yourself with fast initial lookups before spawning workers:

```text
<analysis>
Core question: <actual information need>
Axes (3+ orthogonal): <axis - what to search, where, why>
Codebase relevant: <yes/no> | External: <yes/no> | Collection: <search-only | browser> | Verification likely: <yes/no>
Scale: <axis count, source territories, target format> | Precision demand: <cost of error> -> lifecycle: <single wave team | research then refinement-debate wave>
Debate need: <contested claims and skeptic perspectives>
</analysis>
```

Create the session directory via Gemination Pro and journal findings in real time (never hoard for an end-of-run dump):

```bash
mkdir -p .omo/ulw-research/$(date +%Y%m%d-%H%M%S)
```

Maintain inside `$SESSION_DIR`:

- `brief.md` (analysis, axis roster, expected truths, and deliverable format)
- `sources-ledger.md` (`[S<n>] <url> - <description>`)
- `wave-<N>-<kind>-<axis>.md` (raw worker returns and verbatim `EXPAND` markers)
- `expansion-log.md` and `excursion-log.md`
- `debate-log.md` (contested claim, skeptic attack, defense evidence, verdict)
- For document deliverables or high-stakes claims: `intent-diff.md`, `claim-graph.md`, and `observation-manifest.md`

If the user did not specify an output format for a report/document request, propose the deliverable format (e.g., editorial HTML, PDF, DOCX, Markdown, or chat synthesis) concisely and record the choice in `brief.md`.

## Phase 1 - Saturation Wave (Parallel Main-Session Swarm)

Launch the entire first wave in one parallel burst via BlackGemini main-session workers - one dedicated worker per orthogonal axis (by codebase slice, source territory, time window, or analytical lens, never overlapping job titles), plus at least one **skeptic / red-team** worker when claims are contested (2 attacking perspectives for `ultradebate`/`hyperdebate`).

Worker ground rules:

- **Read-only**: Workers NEVER write journal or session files. Only the parent orchestrator writes `$SESSION_DIR`.
- **No recursion**: Explicitly instruct every worker NOT to load `ulw-research` or spawn nested workers/teams. Depth comes from the parent's expansion waves.
- **Self-contained spawn prompt**: Every worker `prompt` includes:
  1. `TASK:` one imperative line naming the role and owned axis.
  2. Budget lift: "This is an explicit exhaustive-research assignment. Do not stop at the first answer; run the full search protocol and report every lead."
  3. Scope: exact paths/repos or search territories, search operators (`site:`, `filetype:`, `intitle:`, exact phrases, date bounds), and entity disambiguation rules (settle canonical identity and first-party URL before expanding).
  4. Required `## EXPAND` tail at the end of every reply:

```markdown
## EXPAND
- LEAD: <discovery not yet investigated> - WHY: <why it matters> - ANGLE: <suggested search>
- DEAD END: <lead explored to exhaustion>
```

Workers with nothing left to expand must write `## EXPAND` followed by `none - <one-line reason>`.

## Phase 2 - Expand, Debate, and Converge

As wave results return:

1. Journal each worker return into `wave-<N>-<kind>-<axis>.md` and update `sources-ledger.md` immediately.
2. Deduplicate every `LEAD` against `expansion-log.md`.
3. Immediately spawn the next parallel expansion wave for unchecked actionable leads.
4. For contested claims, spawn a fresh **skeptic / red-team** BlackGemini worker with the collected evidence to attack source independence, methodology, framing, and contradictions; log each round in `debate-log.md`.
5. **Excursions (max depth 2)**: Open a bounded detour only on a contradiction with a locked claim, a finding that changes the recommendation, an unowned territory, or user steering; log ENTER and EXIT in `excursion-log.md`.
6. **Convergence**: Stop expanding only when (a) zero unchecked leads remain, (b) 3 consecutive waves produce no new actionable leads, or (c) expansion depth reaches 5 waves (pause and ask the user).

## Phase 3 - Verify Contested Claims

- **Code / behavior / performance claims**: Spawn a verification worker to run a minimal self-contained script against real runtimes, capture stdout/stderr and runtime versions, and journal `CONFIRMED` / `REFUTED` / `PARTIAL` to `verify-<slug>.md`.
- **High-risk non-code claims (numeric, legal, financial, dated, causal)**: Require at least 2 independent source domains, 1 active counter-search seeking refutation, primary-source backing, and explicit temporal grounding (`observed_at`, `valid_at`). Move unverified claims to an Unresolved or Refuted section.

## Phase 4 - Synthesize and Deliver

Write `$SESSION_DIR/SYNTHESIS.md` covering:

- Executive summary (2-3 paragraphs answering the core question)
- Findings by theme (consensus, citations, verified yes/no)
- Codebase findings (absolute paths with line numbers, if applicable)
- Verified claims and Debate record (attack, defense, surviving verdict)
- Contradictions, Gaps, and Expansion trace
- Ranked Sources (URL, summary, reliability, access date)

Label every number's lineage as `MEASURED` (cited source), `ASSUMED` (stated rationale), or `DERIVED` (explicit formula). Search in English for breadth when appropriate, and deliver in the user's language while quoting sources verbatim.

Before finishing:

- Confirm every spawned BlackGemini worker has reached terminal status (stop any stragglers via `POST /api/workers/<id>/stop`).
- If a document deliverable (PDF, DOCX, HTML report, slides) was requested, render it cleanly and run visual/proofread checks before handing off.
- End with a brief closing telemetry line: total sources (and unique domains), waves run, verifications executed, and elapsed minutes.

## Gotchas

- Never fall back to native `invoke_subagent` while BlackGemini's local API/MCP is healthy.
- Never print the `local-api.json` bearer token to stdout, logs, or chat.
- Never let workers write `$SESSION_DIR` files or recursively invoke `ulw-research`.
- Never stop after Wave 1 just because "enough was found"; follow the convergence rules.
- Never present derived estimates as measured facts or omit citations on deliverable claims.
