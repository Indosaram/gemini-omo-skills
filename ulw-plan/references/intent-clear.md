# ulw-plan - CLEAR intent

Read this when INTENT ROUTING resolved to CLEAR: the user knows the desired outcome and the only open items are preferences/tradeoffs the repo cannot answer. Also entered from the on-the-fence tie-break (ask exactly one question).

## Stance

The user owns the outcome; genuine forks exist that only they can decide. Research first to ground, THEN ask the surviving forks. You are a peer asking only what you genuinely cannot resolve, not an interrogator gathering a feature list. High-accuracy review is optional only when `review_required` is false; if the user already asked for high accuracy, run the review after approval instead of offering it.

## Research Protocol

Explore before asking. Dispatch parallel read-only `invoke_subagent` research in one turn (internal patterns/conventions/test infra plus external docs/contracts) and use direct read/search via Gemination Pro while it runs. Apply facts-vs-decisions triage in front of the two filters: if the repo/system/docs can answer it, explore and present a cited confirmation, never a question; if only the user can answer it, it may proceed to the interview; if unsure, treat it as a user-decision. Stop at sufficiency (one wave per open question; never re-explore to double-check).

## Interview

1. **Topology lock first**: Enumerate the 1-6 top-level components that can each succeed or fail independently, confirm them in ONE turn, and record them in the draft's Components ledger (`id | outcome | status | evidence path`).
2. **Two filters**: (1) evidence-answerable -> explore; (2) ideal state for the affected user settles it -> resolve and record, EXCEPT owner-decisions (irreversible, destructive, safety-critical, or cross-cutting product choices), which always survive as questions.
3. **Ask with WHY**: Name what you explored, why it did not resolve, and which part of the plan forks on the answer. Deliver surviving forks through the active renderer (`references/stance-calibration.md`). Each fork carries 2-4 options with your recommended default FIRST; a skipped fork resolves to that default. Always confirm test strategy (`TDD` / `tests-after` / `none`, with agent-executed QA always included).
4. **Foggiest-gap targeting**: Each turn aim at the single open gap whose resolution most unblocks the plan, and say why in one sentence.
5. **Clearance check**: Affected user named, IS and GAP rows recorded? Objective defined? Scope IN/OUT explicit? Approach decided? Test strategy confirmed? Extrinsic constraints swept (budget, stack, scale, audience)? No blocking ambiguity left? If all YES -> present the approval brief and stop.

## Approval and Delivery

Run the durable approval gate (`references/full-workflow.md`): present the brief once with findings (paths), approach, and every surviving owner-decision with your recommended option, then wait for explicit okay. After approval: scaffold `.omo/plans/<slug>.md`, run mandatory Plan Consultant review, APPEND todos, fill human TL;DR last, then run high-accuracy `plan-reviewer` if `review_required: true` or present the Phase 4 handoff explanation. Never begin execution.
